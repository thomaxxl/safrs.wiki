# HTTP methods and write hooks

Set `http_methods` on the model before exposing it. Both adapters use this setting when generating routes. For a read-only resource, put `http_methods = {"GET"}` in the model body. For a resource that accepts POST and GET, use `{"GET", "POST"}`. Check [relationship method rules](Relationships-and-Includes#which-methods-are-available) separately.

## Client-generated IDs and upserts

By default, `allow_client_generated_ids` is false. Omit `data.id` on a create. With client IDs disabled, legacy mode can ignore a supplied ID and [strict mode](Compatibility) returns `403`.

When you enable client IDs, supply a nonempty string `data.id` or all required primary key fields on each create. With the default `upsert = True`, a POST matching an existing ID updates that row. A new ID creates a row. To accept client IDs for creation only, put these settings on the model.

```python
class Device(SAFRSBase, db.Model):
    __tablename__ = "Devices"
    id = db.Column(db.String, primary_key=True)
    label = db.Column(db.String)
    allow_client_generated_ids = True

    class SAFRSConfig:
        upsert = False
```

A successful create returns `201`. An existing-row upsert returns `200`. If another request inserts the same ID between lookup and creation, the insert can fail with `409`. Fetch the current row before deciding whether to update it. Removing the PATCH route alone still allows POST upserts when enabled.

- Flask applies the POST route policy and checks `method_decorators["upsert"]` or its `"patch"` fallback for an existing row.
- FastAPI uses `create_dependencies` for a new row and `update_dependencies` for an existing row.
- Both check read permission before returning a resource. A denied response can roll back the write.

## Customize a write

Use [attribute validators](JSON-encoding-and-decoding) for one field. Use `_s_post`, `_s_patch` or `_s_delete` for model behavior that spans fields. Preserve the parent method's return value and let SAFRS manage [commit and rollback](Transactions-and-Sessions).

This method belongs inside a model that has a `name` column. It rejects a blank name when updating the record.

```python
def _s_patch(self, **attributes):
    from safrs import ValidationError

    if "name" in attributes and not str(attributes["name"] or "").strip():
        raise ValidationError("Name is required")
    return super()._s_patch(**attributes)
```

For access checks, use [Flask decorators](HTTP-Method-Decorators) or [FastAPI policies](FastAPI-Authorization). See [bulk requests](Bulk-Requests) for batches.
