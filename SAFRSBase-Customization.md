# Customize model behavior

Use [model settings](SAFRSBase#model-settings) for fixed exposure rules. Override a method when behavior depends on request data or the current caller. Put the methods below on your `SAFRSBase` subclass.

## Collection queries

| Member | How to use it |
| --- | --- |
| `cls._s_query` | Base SQLAlchemy query for the active session. Access it as a property |
| `filter(cls, value)` or `_s_filter(cls, *args, **kwargs)` | Interpret `filter=`. [Declare inspected fields](JsonApi-filtering#define-a-custom-filter) with `@jsonapi_filter_fields` |
| `_s_query_scope(cls, query_or_items)` | [Restrict visible rows](Access-Control#scope-rows-before-counting-them) before counting and paging |
| `_s_get(cls, **kwargs)` | Return a filtered, scoped collection. Call `super()._s_get(**kwargs)` to preserve the default filtering and scope |

For example, on a model with a Boolean `active` column, this class method limits the main collection to active records.

```python
@classmethod
def _s_get(cls, **kwargs):
    return super()._s_get(**kwargs).filter(cls.active.is_(True))
```

This example assumes the parent returns a SQLAlchemy query. Leave ordering, counting and slicing to SAFRS. Generated page totals come from the scoped collection. Overriding `_s_count` alone will not change those totals. For mandatory visibility restrictions, also cover single IDs, includes and related routes through [access control](Access-Control).

## Writes

| Method | When to use it |
| --- | --- |
| `_s_post(cls, jsonapi_id=None, **params)` | Validate or enrich creation data before delegating to the parent class method |
| `_s_patch(self, **attributes)` | Validate a partial update or an existing-row upsert |
| `_s_delete(self)` | Customize deletion while preserving ORM behavior |

Keep the parent return value. Raise `ValidationError` for unacceptable input. Use `current_session()` and let the [transaction owner](Transactions-and-Sessions) commit. `_s_expunge()` detaches an instance from the session. Use `_s_delete()` for deletion. See the [PATCH example](HTTP-Methods#customize-a-write).

## Fields and responses

- `_s_check_perm(property_name, permission="r")` checks readable and writable fields. `_s_check_instance_access(action)` checks an individual object. See [permissions](Access-Control).
- Add [`@jsonapi_attr`](JSON-encoding-and-decoding) for a single computed field or override `to_dict(self)` for the attributes object.
- The class method `_s_meta(cls)` returns a dictionary used for `meta.instance_meta` on instance reads. Review custom metadata for information that should be restricted.
- `_s_sample_id(cls)` and `_s_sample_dict(cls)` supply static [documentation examples](Custom-Documentation). Return synthetic values that match the public schema.
