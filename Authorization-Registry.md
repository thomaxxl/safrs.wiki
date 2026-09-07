# Lightweight Authorization Registry

SAFRS provides an optional SQL-backed authorization registry for applications
that need row- and field-level permissions. Authentication remains the
application's responsibility: SAFRS receives a trusted `AuthContext` containing
the current scope and effective user/group subjects.

The registry is allow-only and default-deny for registered models. Access to a
field requires both a resource grant for the row and a grant for that field.
Grants from the user and their groups combine by union; existing SAFRS exposure,
HTTP method, read-only, decorator/dependency, query-scope, and object policies
remain additional restrictions.

When no registry is configured, SAFRS retains its existing behavior and does
not query the grant table.

## Registration

Declare the registry against the same SQLAlchemy metadata used by the
application's migrations, then register each protected model with a stable
application-owned key:

```python
from safrs import AuthContext, AuthorizationRegistry, SafrsApi

authz = AuthorizationRegistry(metadata=db.metadata)
authz.register(
    Invoice,
    key="billing.invoice",
    tenant_column=Invoice.tenant_id,
)

def principal():
    return AuthContext(
        scope_key=f"tenant:{current_user.tenant_id}",
        subject_keys=(f"user:{current_user.id}", *current_user.group_keys),
        tenant_id=str(current_user.tenant_id),
    )

api = SafrsApi(
    app,
    app_db=db,
    authorization=authz,
    principal_provider=principal,
)
api.expose_object(Invoice)
```

For FastAPI, supply the same context through a native dependency:

```python
async def principal(user=Depends(authenticated_user)):
    return AuthContext("billing", (f"user:{user.id}", *user.group_keys))

api = SafrsFastAPI(
    app,
    app_db=db,
    authorization=authz,
    principal_dependency=principal,
)
api.expose_object(Invoice)
```

The adapter freezes model registrations during startup. A registry cannot span
different metadata objects. The first release supports a single integer or text
primary key; unsupported identity mappings fail during registration.

## Grant table and migrations

`AuthorizationRegistry.bind()` adds a `safrs_auth_grant` table declaration to
the application's metadata but never creates the physical table. Create it
through Alembic or the application's normal migration process.

The table contains:

| Column | Purpose |
|---|---|
| `id` | Integer primary key |
| `scope_key` | Application or tenant namespace |
| `subject_key` | User, group, or role supplied by the application |
| `model_key` | Stable registered model identifier |
| `object_key` | Model scope or canonical row identity |
| `field_key` | Resource gate or explicit field/relationship name |
| `action` | `create`, `read`, `update`, or `delete` |

Keep the generated uniqueness constraint across scope, subject, model, action,
object, and field; the resource lookup index; and the action/create/delete
checks. The empty model/resource markers are internal. Public helpers use
`object_id=None` and `field=None`.

## Creating and revoking grants

Grant administration is trusted application code, not a generated HTTP API.
Helpers use the caller's session and never commit:

```python
authz.grant(
    db.session,
    scope_key="tenant:7",
    subject_key="group:finance",
    Model=Invoice,
    action="read",
    object_id=42,
)
authz.grant(
    db.session,
    scope_key="tenant:7",
    subject_key="group:finance",
    Model=Invoice,
    action="read",
    field="amount",
)
db.session.commit()
```

Omit `object_id` for a model-wide grant. Create grants are model-scoped; delete
grants are resource-only. There is no wildcard field grant, implicit owner,
administrator bypass, role hierarchy, explicit deny, or public grant-management
endpoint.

`grant()` is idempotent. `revoke()` removes the matching grant in the caller's
transaction. A new operation observes committed revocations according to the
database's transaction isolation and the application's identity refresh policy.

An optional `after_create(registry, session, context, instance)` callback can
bootstrap exact grants. It runs in the resource transaction, so a failure or a
denied write response rolls back both the resource and its grants.

## Enforcement behavior

- Correlated SQL `EXISTS` predicates authorize rows before client filters,
  sorting, counts, and pagination.
- Filtering or sorting by a normal field also requires read permission for that
  field on every candidate row.
- Direct reads return the same 404 for a missing and an unreadable row.
- Field masks are applied before getters run. Denied relationships are omitted.
- Relationship targets use their own authorized SQL relation, including when
  reached from an unregistered parent.
- Existing-row POST upserts require update grants; new-row POST requests require
  create grants.
- Authorization checks use the original submitted field set, including
  same-value assignments and values that parsing would otherwise discard.
- A POST/PATCH response containing a resource must be readable. Denial returns
  403 and rolls back the write.
- Row deletion removes exact-row grants in the same transaction. PostgreSQL
  uses target-row locking; SQLite uses an immediate write reservation for the
  grant/delete lifecycle.

FastAPI principal dependencies retain normal dependency caching and generator
cleanup. SAFRS does not replay arbitrary route dependencies or synthesize GET
requests during response authorization.

## First-release boundaries

The registry protects supported SAFRS-managed operations. It does not sandbox
trusted Python, arbitrary ORM or raw SQL, custom application routes, or arbitrary
serializer/RPC output.

Until an application provides a reviewed integration, SAFRS rejects these paths
when protected models are involved:

- relationship link, unlink, or replacement;
- nested create/update/upsert;
- client-supplied foreign keys and writable aliases that could hide FK changes;
- deletes with detected cascade, orphan, join-table, or other cross-row effects;
- RPC methods owned by registered models.

Custom `to_dict` and `_s_meta` implementations on registered models must be
marked `@authorization_safe`; the application remains responsible for honoring
the authorized field contract. Protected custom collection hooks must return a
composable, unpaginated SQLAlchemy query.

See the runnable
[`ex17_authorization_registry.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex17_authorization_registry.py)
example for a minimal Flask application.
