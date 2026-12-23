# Manage sessions and transactions

Use `current_session()` from `safrs` in model hooks, dependencies and [RPCs](RPC). It selects the request session for the active API. For example, an authenticated request can store a verified principal for use in [row scopes](Access-Control).

```python
from safrs import current_session


def set_tenant(identity):
    current_session().info["tenant_id"] = identity.tenant_id
```

## Let SAFRS manage a write

Keep `db_commit = True` for automatic commits. Use `current_session().flush()` to obtain a generated ID inside a hook. Committing early can make a change permanent even if a later check fails. SAFRS checks returned resources before committing managed writes. Validation, authorization and commit failures can reject the request.

A tracked write to a concrete model declaring `db_commit = False` disables automatic commit for the entire request, including changes to other models. The transaction owner must commit before returning success. Uncommitted work can be rolled back during cleanup. Set the flag directly on each model that requires manual ownership.

## Bind the database

- **Flask** — pass `app_db=db` or use the application's Flask-SQLAlchemy extension. Flask-SQLAlchemy removes its scoped session on context teardown.
- **FastAPI** — pass `session_factory=sessionmaker(bind=engine)` for a fresh synchronous session per request. Use a driver that supports sequential use across worker threads. The binding covers generated routes and custom routes using `api.default_dependencies`. Set `cleanup_session=False` only if your application owns closing or removing the session.
- **Multiple apps** — pass each adapter its own `app_db`. Without an explicit binding, the FastAPI adapter captures the legacy global database at construction. Direct access to `safrs.DB.session` still uses that global.

For a script, `with api.runtime_context():` selects the API's database binding. The Flask adapter also enters the app context. On FastAPI this selects the fallback database and does not start a request session. A copied request context expires when the request ends. Create and close a separate session for background work.

## FastAPI responses and errors

A read stream retains the session during delivery. Complete all database writes before returning a streaming response.

To translate an application exception that reaches operation or commit handling, pass a mapping like this to `SafrsFastAPI`. Here `RuleViolation` is an exception defined by your app.

```python
from fastapi import HTTPException

handlers = {RuleViolation: lambda exc: HTTPException(422, "Rule rejected")}
# Pass exception_handlers=handlers when constructing SafrsFastAPI.
```

The closest matching exception class wins. Use a synchronous callback returning an `HTTPException` with a public message. `expected_validation_exceptions` maps designated validation exceptions to `400` and can expose their text. Use only exceptions whose messages are suitable for clients.
