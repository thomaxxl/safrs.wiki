# Map a resource with SAFRSBase

Put `SAFRSBase` before your SQLAlchemy base in the inheritance list. Define a primary key and call `api.expose_object(Model)` after configuring your mappings. Use `db.Model` with [Flask](API-Creation) or a declarative base with [FastAPI](Quickstart-FastAPI).

This Flask resource exposes a read-only directory. The API omits `internal_note`.

```python
class User(SAFRSBase, db.Model):
    __tablename__ = "Users"
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String, nullable=False)
    internal_note = db.Column(db.String)

    http_methods = {"GET"}
    exclude_attrs = ["internal_note"]
```

## Names and identifiers

| Model value | Default | Example |
| --- | --- | --- |
| `_s_collection_name` | `__tablename__`, falling back to class name | `/api/Users/` |
| `_s_type` | Class name | `"type": "User"` |
| `instance.jsonapi_id` | String derived from the primary key | `"id": "1"` |

The resource members `type` and `id` are reserved. A mapped attribute named `type` appears as `Type`. For an existing schema, you can also [map the column to another Python name](Exposing-Existing-Databases).

For composite keys, SAFRS joins key values with `_` by default. Choose a delimiter that cannot occur in the component values. Use the returned identifier as a single string in URLs, linkage and PATCH bodies. The optional [authorization registry](Authorization-Registry) requires a single-column key.

## Model settings

Set these attributes directly on the class before exposure.

| Setting | Use |
| --- | --- |
| `http_methods` | Allow selected [HTTP methods](HTTP-Methods). Review related routes and RPCs separately |
| `exclude_attrs` and `exclude_rels` | Omit named attributes or relationships from the normal resource representation |
| `allow_client_generated_ids` | Enable client-assigned IDs. Defaults to `False` |
| `db_commit` | Enable automatic commits. Defaults to `True`. See [transaction ownership](Transactions-and-Sessions) |

For additional options, define a nested `SAFRSConfig` or use a dictionary such as `__safrs_config__ = {"upsert": False}` inside the model. Inspect `User.safrs_config` for the resolved values.

```python
class SAFRSConfig:
    upsert = False
    allow_add_rels = False
```

- `expose=True` allows registration. Setting it to `False` makes the adapter refuse exposure.
- `upsert=True` permits an existing-row update on POST when client IDs are enabled. See [upserts](HTTP-Methods#client-generated-ids-and-upserts).
- `allow_add_rels=True` allows relationship input during creation, subject to permissions. Use [dedicated routes](Relationships-and-Includes) for subsequent membership changes.
- `pk_delimiter="_"` separates composite key components. `url_root` controls the base for generated model links where used. Set the adapter's `prefix` to change routes.

See [model hooks](SAFRSBase-Customization), [existing tables](Exposing-Existing-Databases) or [services without a mapped table](Instances-without-a-SQLAlchemy-model).
