# Dependency injection in FastAPI

*December 4, 2026*

Imagine adding `GET /drafts` to a blog API. Editors can read unpublished titles. Subscribers can sign in, but drafts are off limits. The handler needs a database connection, and by the time it queries for titles, someone should already have checked who is asking.

In FastAPI, a handler can declare those prerequisites in its signature or decorator. `Depends(get_db)` tells FastAPI to call `get_db` when a request arrives and supply its result. A dependency can declare prerequisites of its own. We'll use that to build a small, runnable drafts API.

## Give the connection a lifetime

Start an `app.py` file with the following block. The example uses Python 3.10+ and its built-in SQLite driver.

```python
import hashlib
import sqlite3
from collections.abc import Iterator
from contextlib import closing
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer

app = FastAPI()


def get_db() -> Iterator[sqlite3.Connection]:
    with closing(sqlite3.connect("blog.db", check_same_thread=False)) as db:
        db.row_factory = sqlite3.Row
        yield db


Database = Annotated[sqlite3.Connection, Depends(get_db)]
```

Code before `yield` acquires the connection. FastAPI resumes the generator during cleanup, so the context manager closes the connection even if a later permission check raises an exception. SQLite's own connection context manager handles transactions, which is why this example uses `closing` explicitly. A write operation should commit its transaction before reporting success. [FastAPI guide to dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)

FastAPI can run synchronous dependencies and handlers on different worker threads during one request. The SQLite option permits that handoff. Each request still opens its own connection.

## Turn a credential into a user

Append this block to `app.py`. The client sends an opaque, randomly generated API token in the `Authorization: Bearer …` header. `HTTPBearer` extracts the credential. Our dependency validates it by looking up its SHA-256 digest and checking that the account is active.

```python
bearer = HTTPBearer(auto_error=False)
Credential = Annotated[HTTPAuthorizationCredentials | None, Depends(bearer)]


def current_user(credential: Credential, db: Database) -> sqlite3.Row:
    if credential is not None:
        digest = hashlib.sha256(credential.credentials.encode()).hexdigest()
        user = db.execute(
            "SELECT username, role FROM users WHERE token_hash = ? AND active = 1",
            (digest,),
        ).fetchone()
        if user is not None:
            return user

    raise HTTPException(
        status_code=401,
        detail="Valid bearer token required",
        headers={"WWW-Authenticate": "Bearer"},
    )


CurrentUser = Annotated[sqlite3.Row, Depends(current_user)]


@app.get("/me")
def me(user: CurrentUser):
    return {"username": user["username"]}
```

The database stores only the digest of the high-entropy token. Disabling an account takes effect on its next request because `current_user` reads its current state. The same lookup supplies the role, so the client never gets to choose its permissions.

## Guard the drafts route

Append the final block. The guard consumes the authenticated user. The handler only needs the database, so the guard belongs in the route decorator.

```python
def require_editor(user: CurrentUser) -> None:
    if user["role"] != "editor":
        raise HTTPException(status_code=403, detail="Editor access required")


@app.get("/drafts", dependencies=[Depends(require_editor)])
def list_drafts(db: Database):
    rows = db.execute("SELECT title FROM drafts ORDER BY title")
    return [row["title"] for row in rows]
```

Follow a subscriber's request through the code. The token lookup succeeds, then `require_editor` raises `403`. The drafts query never runs. For an editor, FastAPI reaches the handler and supplies the same connection it used for authentication. By default, it reuses a dependency's result within a request. If a whole group of routes has this policy, attach `dependencies=[Depends(require_editor)]` to an `APIRouter`. [FastAPI guide to sub-dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/sub-dependencies/)

## Try all three outcomes

In the same directory, save this as `seed.py`. It creates a local demo database and prints an editor token and a subscriber token. Rerunning it rotates both demo tokens.

```python
import hashlib
import secrets
import sqlite3

with sqlite3.connect("blog.db") as db:
    db.execute(
        "CREATE TABLE IF NOT EXISTS users (username TEXT PRIMARY KEY, "
        "role TEXT NOT NULL, token_hash TEXT UNIQUE NOT NULL, active INTEGER NOT NULL)"
    )
    db.execute("CREATE TABLE IF NOT EXISTS drafts (title TEXT PRIMARY KEY)")
    db.execute("INSERT OR IGNORE INTO drafts VALUES (?)", ("First draft",))
    for role in ("editor", "subscriber"):
        token = secrets.token_urlsafe(32)
        digest = hashlib.sha256(token.encode()).hexdigest()
        db.execute("INSERT OR REPLACE INTO users VALUES (?, ?, ?, 1)", (role, role, digest))
        print(f"{role}: {token}")
```

From an activated virtual environment, run:

```sh
python -m pip install fastapi uvicorn
python seed.py
python -m uvicorn app:app
```

In another terminal, replace the placeholders with the printed tokens.

```sh
curl -i http://127.0.0.1:8000/drafts
curl -i -H "Authorization: Bearer <subscriber-token>" http://127.0.0.1:8000/drafts
curl -i -H "Authorization: Bearer <editor-token>" http://127.0.0.1:8000/drafts
```

Expect `401` with a bearer challenge, `403` for the signed-in subscriber, and `200` with `["First draft"]` for the editor. Try the subscriber token on `/me` as well. Its success there shows exactly which decision belongs to authentication and which belongs to the route guard.
