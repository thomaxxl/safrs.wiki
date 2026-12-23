# Protect FastAPI endpoints

Use `dependencies` for work tied to a route, such as authentication or rate limiting. Use operation policies when the same model can also be accessed through relationships, includes, RPC results or write responses.

In the [FastAPI quickstart](Quickstart-FastAPI), replace the adapter and registration with the following code. It assumes your middleware sets `request.state.user` to a verified identity with `can_read` and `can_edit` flags.

```python
from fastapi import Depends, HTTPException, Request


def require_reader(request: Request):
    user = getattr(request.state, "user", None)
    if not getattr(user, "can_read", False):
        raise HTTPException(403, "Read access required")


def require_editor(request: Request):
    user = getattr(request.state, "user", None)
    if not getattr(user, "can_edit", False):
        raise HTTPException(403, "Edit access required")


api = SafrsFastAPI(
    app, prefix="/api", app_db=database, session_factory=Session,
    docs_dependencies=[Depends(require_reader)],
)
api.expose_object(
    User,
    read_dependencies=[Depends(require_reader)],
    create_dependencies=[Depends(require_editor)],
    update_dependencies=[Depends(require_editor)],
    delete_dependencies=[Depends(require_editor)],
)
```

`docs_dependencies` protects `/docs`, `/redoc`, `/openapi.json` and `/swagger.json` separately. To authenticate with a dependency instead of middleware, include it on the documentation routes as well.

## Which checks run

| Request | Policies |
| --- | --- |
| GET collection or instance | Read |
| POST new row | Create, then read the returned resource |
| POST existing-row upsert or PATCH | Update, then read the returned resource |
| DELETE | Delete, including affected cascade targets |
| Read a relationship or include | Read on parent and traversed targets |
| Change a relationship | Update on parent and affected targets, link or unlink checks, then read any returned resources |
| RPC | Read for GET, update for writes, read checks on resource results |

Global and model policies are additive. Pass any of the four operation lists to `SafrsFastAPI` for all models or to `expose_object` for one model. Ordinary `dependencies` on the adapter apply to all generated resource routes. On a model they apply only to its own routes. Replace Flask `decorators`, `custom_decorators` and `method_decorators` with FastAPI dependencies.

## Check individual rows

A policy runs once per model and operation in a request. It sees the original request, so a read check after POST still sees POST. For individual objects use a synchronous or async `response_authorizer(model, instance, request)` on the adapter or model. Return `False` or raise to deny. Denial rejects the document and rolls back an automatically managed write. Apply a [query scope](Access-Control) for correct totals and page links.

Policies support callables, `Depends`, `Security`, nested dependencies, overrides and generators. Use `request.state` to share the principal with an ordinary dependency. Operation policies have their own dependency cache. Their generator cleanup runs before [automatic commit](Transactions-and-Sessions).
