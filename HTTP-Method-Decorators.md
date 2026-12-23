# Protect Flask endpoints

In the [Flask quickstart](API-Creation), have your authentication middleware set `g.can_read` and `g.can_edit` before dispatch. The following example denies requests when the corresponding flag is absent. Add the decorator before constructing the API and replace the original registration.

```python
from functools import wraps
from flask import abort, g


def require(flag):
    def decorate(view):
        @wraps(view)
        def checked(*args, **kwargs):
            if not getattr(g, flag, False):
                abort(403)
            return view(*args, **kwargs)
        return checked
    return decorate


reader = require("can_read")
editor = require("can_edit")

with app.app_context():
    api = SafrsApi(app, app_db=db, prefix="/api", docs_decorators=[reader])
    api.expose_object(User, method_decorators={
        "get": [reader],
        "post": [editor],
        "patch": [editor],
        "delete": [editor],
    })
```

Keep the quickstart's database initialization and seeding. An editor needs read access to receive a created or updated resource. The example uses `docs_decorators` to restrict Swagger UI and the schema even when debugging.

## Choose a decorator

- Pass a list to `method_decorators` to apply the same checks to all methods, or use lowercase keys as above. HEAD falls back to GET unless you specify `"head"`.
- For an existing-row POST [upsert](HTTP-Methods), the POST check runs and SAFRS also checks `"upsert"` or its `"patch"` fallback. Keep access checks safe to run when the original HTTP verb differs from the operation being authorized.
- Model `decorators` and `custom_decorators` can wrap generated endpoints. A relationship can have its own decorators and allowed methods. Check permissions on the target model too, including access through includes.
- Pass a synchronous `response_authorizer=check_row` to `api.expose_object` for returned objects. The callback receives `(model, instance, request)`. Returning `False` denies the response. Use a [query scope](Access-Control#scope-rows-before-counting-them) to omit rows before pagination.

For FastAPI use [operation dependencies](FastAPI-Authorization).
