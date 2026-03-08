# SAFRSBase

- Applies to: Flask and FastAPI
- Best sources: [`safrs/base.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/base.py), [`safrs/jabase.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/jabase.py)
- Related pages: [Customization](Customization), [SAFRSBase Customization](SAFRSBase-Customization), [JSON:API Basics](API-Functionality)

`SAFRSBase` is the main model mixin that turns a SQLAlchemy model into a JSON:API resource.

In most SAFRS applications, your model classes inherit from both `SAFRSBase` and `db.Model`:

```python
class User(SAFRSBase, db.Model):
    __tablename__ = "Users"
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String, default="")
```

Once the model is exposed through `SAFRSAPI` or `SafrsFastAPI`, SAFRS uses `SAFRSBase` to:

- derive the JSON:API resource type and id
- serialize attributes and relationships
- create objects from POST payloads
- update objects from PATCH payloads
- discover `@jsonapi_rpc` methods
- generate sample data for API documentation

## Commonly used capabilities

- `_s_post(...)` handles object creation
- `_s_patch(...)` handles updates
- `_s_filter(...)` lets you customize filtering
- `_s_check_perm(...)` can gate read/write access
- `_s_count()` can override expensive collection counts
- `_s_meta()` can add resource metadata
- `_s_get_jsonapi_rpc_methods()` discovers custom RPC endpoints

## Important class-level settings

Common attributes that applications override include:

- `http_methods`
- `exclude_attrs`
- `exclude_rels`
- `allow_client_generated_ids`
- `db_commit`

These shape what the generated API exposes, but the exact behavior still depends on the active Flask or FastAPI adapter.

## Relationship and serialization behavior

`SAFRSBase` inspects the SQLAlchemy mapper to determine:

- which columns become JSON:API attributes
- which relationships become JSON:API relationships
- how identifiers are built from primary keys

That means most customization starts at the SQLAlchemy model layer, not in the API router.

## When to use JABase instead

If you want JSON:API resources without a normal SQLAlchemy table-backed model, look at [`safrs/jabase.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/jabase.py) and [Instances without a SQLAlchemy model](Instances-without-a-SQLAlchemy-model).

## Read next

- [SAFRSBase Customization](SAFRSBase-Customization) for override points
- [JSON Encoding and Decoding](JSON-encoding-and-decoding) for serialization patterns
- [Access Control](Access-Control) for permission hooks
