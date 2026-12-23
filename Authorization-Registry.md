# Grant access to rows and fields

Use `AuthorizationRegistry` when your application stores permissions for individual users or groups. Registered models deny access by default. Models you leave unregistered retain their normal SAFRS policies. Existing route, field and object restrictions still apply.

## Register a model

In the [Flask quickstart](API-Creation), define the registry after `User` and before creating tables. Use the same metadata as your migrations. Register the authentication `before_request` handler **before constructing `SafrsApi`** so `g.user.id` is available when SAFRS resolves the principal. Reject unauthenticated requests in that handler.

```python
from flask import g
from safrs import AuthContext, AuthorizationRegistry

registry = AuthorizationRegistry(metadata=db.metadata)
registry.register(User, key="directory.user")


def principal():
    return AuthContext(scope_key="directory", subject_keys=(f"user:{g.user.id}",))


with app.app_context():
    db.create_all()
    api = SafrsApi(
        app, app_db=db, prefix="/api",
        authorization=registry, principal_provider=principal,
    )
    api.expose_object(User)
```

Keep the quickstart's seed row. For a persistent database, migrate the declared `safrs_auth_grant` table with its constraints and indexes before serving requests. The registry declares the table in metadata and leaves creation to your application.

Register all protected models before constructing the adapter, which freezes the registry. Use stable, unique keys and a single integer or text primary key. Composite keys, UUID keys and custom collations are unsupported.

For [FastAPI](FastAPI-Authorization), instantiate the registry with `Base.metadata` and pass `authorization=registry, principal_dependency=principal` to `SafrsFastAPI`. Define the principal as a FastAPI dependency returning `AuthContext` from the authenticated user.

## Allow a user to read one name

Run this in trusted application code after creating user 1. User 7 will be able to read user 1's identifier and `name`.

```python
with app.app_context():
    for field in (None, "name"):
        registry.grant(
            db.session, scope_key="directory", subject_key="user:7",
            Model=User, action="read", object_id=1, field=field,
        )
    db.session.commit()
```

- `field=None` permits the resource itself. Grant each visible attribute or relationship separately. A related resource also needs its own permissions.
- Omit `object_id` for a grant covering the model. Omit `field` for a resource grant. Neither omission grants every field.
- To revoke one grant, call `registry.revoke` with its scope, subject, model, action, object and field. Both helpers use the caller's transaction. Commit or roll back explicitly.
- Include trusted group keys in `subject_keys` to combine user and group grants within one scope. The default `max_subjects` is 100.

## Plan for writes

| Action | Required grants |
| --- | --- |
| `read` | Resource plus visible fields. Fields used for filtering and sorting also require read access |
| `create` | Model-wide resource and submitted fields |
| `update` | Resource and submitted fields, including existing-row POST upserts |
| `delete` | Resource only |

An unreadable single resource returns `404`. A create or update that cannot return its representation fails with `403` and rolls back. To grant access to a new row in the same transaction, pass `after_create=callback` to the registry. Its signature is `callback(registry, session, context, instance)`. Deleting a row removes its exact grants.

For tenant-specific access, pass `tenant_column=Model.tenant_id` to `register`, provide `tenant_id` on `AuthContext` and on exact `grant` calls, and isolate scopes by tenant. Generic creates must supply the matching tenant. Generic updates cannot change identity or tenant.

## Check that your API fits

Reads and includes are supported. Protected operations reject relationship mutations, nested writes, foreign key input involving protected models, deletes with detected cross-row effects and RPCs on registered models. Writable computed aliases on models in protected relationships are also restricted.

Return a composable, unpaginated SQLAlchemy query from custom collection hooks. Review custom `to_dict` and `_s_meta` methods for disclosure before marking them `@authorization_safe`. The marker declares that your code enforces the policy. Custom routes, raw SQL and direct ORM access remain your application's responsibility.

See the [Flask example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex17_authorization_registry.py) for a self-contained demonstration. Replace its demonstration identity header with application authentication.
