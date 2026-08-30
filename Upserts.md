# Upserts

SAFRS supports create-or-update behavior for collection `POST` requests. Upsert is enabled when both of these model settings allow it:

```python
class Account(SAFRSBase, db.Model):
    allow_client_generated_ids = True

    class SAFRSConfig:
        upsert = True
```

The legacy `_s_upsert = True` override remains supported. Upsert is enabled by default, but a client-supplied id is accepted only when `allow_client_generated_ids` is true.

## HTTP behavior

- A `POST` whose id does not exist creates the resource and returns `201 Created`.
- A `POST` whose id already exists updates the resource and returns `200 OK`.
- The update branch runs `_s_patch` and then applies relationship changes. This gives POST upserts the same field permissions, parsing, validation, and update hooks as PATCH.
- Disabling the PATCH route does not disable upsert. `http_methods` controls route exposure, while `SAFRSConfig.upsert` controls whether POST may update an existing id.

Set `upsert = False` when collection POST must only create resources.

## Flask authorization

Flask `method_decorators` can distinguish creation from the update branch of POST:

```python
api.expose_object(
    Account,
    method_decorators={
        "post": [authorize_create],
        "patch": [authorize_update],
        "upsert": [authorize_upsert],
    },
)
```

`"upsert"` is a SAFRS operation key, not an HTTP method. It is evaluated only after SAFRS resolves the supplied id to an existing row and before any mutation occurs.

If the mapping does not contain an `"upsert"` key, SAFRS falls back to the `"patch"` decorators. An explicitly configured empty `"upsert": []` disables that fallback. A plain decorator list still wraps the complete POST request and therefore protects both creation and update branches.

Relationship traversal follows the same fail-closed rule: a parent POST that can upsert a protected related model also receives the related model's upsert policy, or its PATCH policy when no upsert policy is present.

## FastAPI authorization

FastAPI dependencies attached through `SafrsFastAPI.expose_object(..., dependencies=[...])` protect the complete POST request, including both create and update branches. Flask `method_decorators` and the `"upsert"` operation key do not apply to the FastAPI adapter.

## Customizing the operation

Override `_s_patch` to customize existing-row updates. Override `_s_post` for creation-specific behavior. The default adapter resolves and authorizes an upsert target before mutation, so custom creation code is not used to reinitialize an existing SQLAlchemy instance.
