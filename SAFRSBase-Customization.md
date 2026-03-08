# SAFRSBase Customization

- Applies to: Flask and FastAPI
- Best source: [`safrs/base.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/base.py)
- Related pages: [SAFRSBase](SAFRSBase), [Customization](Customization), [Access Control](Access-Control), [Filtering](JsonApi-filtering)

Most SAFRS customization happens by overriding methods or class attributes on your `SAFRSBase` subclass.

## Most useful override points

### Object lifecycle

- `_s_post(cls, jsonapi_id=None, **params)`  
  Called for JSON:API `POST` creation.

- `_s_patch(self, **attributes)`  
  Called for JSON:API `PATCH` updates.

- `_s_expunge(self)`  
  Useful when you want custom cleanup before deletion or session removal.

### Filtering and querying

- `_s_filter(cls, *filter_args, **filter_kwargs)`  
  Handles custom `filter=` behavior.

- `_s_query(cls)`  
  Override or wrap the base query used for collection access.

- `_s_count(cls)`  
  Return a custom count if the default count query is too expensive.

### Serialization

- `_s_jsonapi_encode(self)`  
  Override low-level output generation only when the normal attribute / relationship flow is not enough.

- `_s_jsonapi_attrs(cls)`  
  Control which attributes are exposed.

- `_s_relationships(cls)` and `_s_relationship_names(cls)`  
  Control relationship exposure.

- `_s_meta(cls)`  
  Provide custom `meta` content.

### Permissions and access control

- `_s_check_perm(cls, property_name, permission="r")`  
  Gate read/write access to attributes and relationships.

### Documentation and examples

- `_s_sample(cls)`
- `_s_sample_id(cls)`
- `_s_sample_dict(cls)`

These methods influence generated documentation examples.

## Common class attributes

You will also often set:

- `http_methods`
- `exclude_attrs`
- `exclude_rels`
- `allow_client_generated_ids`
- `db_commit`

These are the fastest way to shape the public API without overriding methods.

## Recommended strategy

1. Start with declarative settings such as `http_methods`, `exclude_attrs`, and `exclude_rels`.
2. Add `_s_check_perm` and `_s_filter` next if you need policy or search behavior.
3. Override `_s_post` or `_s_patch` only when you need custom creation/update workflows.
4. Override `_s_jsonapi_encode` only as a last resort.

## Keep overrides narrow

Try to preserve the JSON:API contract and let SAFRS keep doing the repetitive work:

- keep SQLAlchemy models authoritative
- avoid overriding multiple low-level methods when one class attribute is enough
- prefer small policy hooks over replacing serialization entirely

## Examples to study

- [`examples/mini_examples/ex06_filtering.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex06_filtering.py) for `_s_filter`
- [`examples/mini_examples/ex16_perm.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex16_perm.py) for `_s_check_perm`
- [`examples/mini_examples/ex01_to_dict.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex01_to_dict.py) for serialization customization
