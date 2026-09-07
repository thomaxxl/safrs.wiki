# Security and Access Control

- Applies to: Flask and FastAPI
- Best examples: [`examples/authentication/demo_auth.py`](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_auth.py), [`examples/authentication/demo_jwt.py`](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_jwt.py), [`examples/mini_examples/ex16_perm.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex16_perm.py)
- Related pages: [Endpoint Decorators](HTTP-Method-Decorators), [CORS](CORS), [Input Validation](Input-Validation)

## Security model overview

SAFRS does not impose a single security model. Instead, it gives you several control points:

- app-wide middleware or framework auth
- model-level decorators
- relationship-level controls
- permission hooks such as `_s_check_perm`

## Flask patterns

Flask SAFRS examples use two main decorator patterns.

### Whole-resource protection with `method_decorators`

`demo_auth.py` protects the exposed resource at registration time:

```python
api = SAFRSAPI(app, host=host, port=port)
api.expose_object(User, method_decorators=[auth.login_required])
```

This is a good fit when every method on the resource should require auth.

### Per-method behavior with `custom_decorators`

`demo_post_auth.py` uses a model-level `custom_decorators` list and inspects the underlying method name:

```python
def post_login_required(func):
    def post_decorator(*args, **kwargs):
        return auth.login_required(func)(*args, **kwargs)

    if func.__name__ in ("post", "patch", "delete"):
        return post_decorator
    return func


class User(SAFRSBase, db.Model):
    custom_decorators = [post_login_required]
```

This pattern lets you protect writes while leaving reads open.

## Permission hooks on the model

For finer-grained policy checks, override `_s_check_perm`. The `ex16_perm.py` example shows the hook shape:

```python
@hybrid_method
def _s_check_perm(self, property_name, permissions="r"):
    return True
```

In real code, return `False` when a field or relationship should not be readable or writable for the current caller.

Relationship mutation checks the relationship itself with
`parent._s_check_perm(name, "w")` for direct POST/PATCH/DELETE and nested
create/upsert payloads. Read permission does not imply write permission.

### Flask response and query authorization

Flask route decorators are ordinary route policies. They run once at the
requested operation boundary and are not replayed for every returned object.
Related-model decorators no longer spread to unrelated parent CRUD or RPC
routes. A target read policy runs only when its relationship/include is
actually requested.

Use `response_authorizer(model, instance, request)` on `expose_object` for a
per-row response decision:

```python
def authorize_invoice(model, invoice, request):
    return invoice.account_id == current_user.account_id

api.expose_object(Invoice, response_authorizer=authorize_invoice)
```

The callback sees concrete resources in collections, relationships, includes,
bulk POST responses, and resource-shaped RPC results. Returning `False` or
raising rejects the whole document and rolls back a write. Existing row-aware
GET decorators should migrate to this callback or
`_s_check_instance_access("read")`.

When unauthorized rows must be invisible rather than making the document
forbidden, override `_s_query_scope` with a database predicate. It runs before
sorting, totals, links, and pagination:

```python
@classmethod
def _s_query_scope(cls, query):
    return query.filter(cls.account_id == current_user.account_id)
```

For background tasks in a process hosting multiple APIs, use
`with api.runtime_context():` to bind the correct database. HTTP requests do
this automatically. FastAPI applications should pass `app_db=` explicitly;
when omitted, the current legacy `safrs.DB` value is captured once when the
adapter is constructed and is never re-read during requests.

## FastAPI contrast

The FastAPI adapter does not support Flask `method_decorators`. Its `expose_object()` signature explicitly tells you to use `dependencies=[...]` instead.

Typical FastAPI pattern:

```python
from fastapi import Depends, FastAPI
from safrs.fastapi import SafrsFastAPI

app = FastAPI()
api = SafrsFastAPI(app, prefix="/api")
api.expose_object(User, dependencies=[Depends(require_token)])
```

Use app middleware or framework auth for cross-cutting policy, and keep Flask-only decorator examples out of FastAPI apps.

FastAPI `dependencies` are ordinary route dependencies: they are neither
propagated to related models nor replayed for response authorization. Use
`read_dependencies`, `create_dependencies`, `update_dependencies`, and
`delete_dependencies` on `SafrsFastAPI` or `expose_object` for explicit model
policies. These receive the original request, including its original method and
body. Move URL-ID-based response checks to
`response_authorizer(model, instance, request)`, which receives each concrete
returned object, including resources in relationships, includes, and RPCs.
Return `False` or raise to reject the whole response and roll back its write.

Plain parent routes do not inherit child policies; requested child access does.
POST upserts require update permission for existing rows and create permission
for new rows. PATCH route availability does not control POST upsert permission.

Keep audits, rate limits and client setup in ordinary dependencies. Share an
authenticated principal through `request.state`; explicit policy dependencies
have their own per-request cache and close their yield resources before commit.
Applications relying on PR #200's implicit replay must migrate their policies
explicitly. See the package's `docs/fastapi-security.md` for the operation table,
lifecycle contract and migration notes.

Configured Flask `docs_decorators` and FastAPI `docs_dependencies` remain
active at DEBUG level. FastAPI documentation dependencies use the native
dependency solver, including nested dependencies, overrides, Security scopes,
and generator cleanup.

Custom `filter`/`_s_filter` hooks must declare the fields they inspect with
`@jsonapi_filter_fields(...)`; undeclared or protected fields are rejected.
Request, JSON nesting, filter, sort, include, bulk, and policy-scan limits are
configurable through the `MAX_*` SAFRS settings.

`JSONType` now writes UTF-8 JSON rather than SQLAlchemy `PickleType` payloads.
Existing pickled columns must be migrated offline from a trusted backup before
upgrading; SAFRS deliberately does not unpickle legacy database bytes at
runtime.

## Optional authorization registry

`AuthorizationRegistry` provides sparse SQL-backed row and field grants while
leaving authentication to the application. Registered models are default-deny;
a resource grant permits the identifier and separate field grants permit
attributes or relationships. User and group subjects combine by union.

```python
from safrs import AuthContext, AuthorizationRegistry

authz = AuthorizationRegistry(metadata=db.metadata)
authz.register(Invoice, key="billing.invoice", tenant_column=Invoice.tenant_id)

def principal():
    return AuthContext(
        scope_key=f"tenant:{current_user.tenant_id}",
        subject_keys=(f"user:{current_user.id}", *current_user.group_keys),
        tenant_id=str(current_user.tenant_id),
    )

api = SafrsApi(app, app_db=db, authorization=authz,
               principal_provider=principal)
```

FastAPI supplies the same context through `principal_dependency=`. The grant
table is added to application metadata but is never created or exposed
automatically; manage it with the application's migrations and trusted admin
code. SQL predicates run before filtering, sorting, counts, and pagination,
and field masks are evaluated before getters.

V1 supports single integer or text primary keys. Protected relationship
mutations, nested writes, generic foreign-key assignments, cross-row delete
effects, and RPCs fail closed until explicitly integrated. See
[Lightweight Authorization Registry](Authorization-Registry) for the complete
configuration, migration, grant, enforcement, and limitation contract.

## Example files

- [`examples/authentication/demo_auth.py`](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_auth.py)
- [`examples/authentication/demo_post_auth.py`](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_post_auth.py)
- [`examples/authentication/demo_jwt.py`](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_jwt.py)
- [`examples/mini_examples/ex16_perm.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex16_perm.py)
- [`examples/mini_examples/ex17_authorization_registry.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex17_authorization_registry.py)
