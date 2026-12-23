# Filter a collection

Use the [quickstart API](API-Functionality) to try these requests. With the default filter strategy, use either bracket filters or a JSON filter. A nonempty `filter=` takes precedence over bracket filters.

## Match exact values

```bash
curl -sS -G "$API/Users/" --data-urlencode 'filter[name]=Ada,Lin' --data-urlencode 'filter[id]=1,2'
```

Values separated by commas match any value in that list. Different fields combine with AND. Use one parameter per field. SAFRS trims and converts the values to the column type. Send a literal comma inside a string using a JSON equality clause instead.

Malformed names, empty list entries, invalid typed values and unavailable fields return `400`. Use readable mapped columns or `id`. To disable filtering for a column, set `filterable = False` on the SQLAlchemy column before exposing the model. Computed `jsonapi_attr` fields need explicit query logic.

## Compare and combine fields

Each JSON clause has `name`, `op` and `val`. This request finds users whose name starts with A and whose ID is at least 1.

```bash
curl -sS -G "$API/Users/" \
  --data-urlencode 'filter={"and":[{"name":"name","op":"like","val":"A%"},{"name":"id","op":"ge","val":1}]}'
```

| Operators | Value |
| --- | --- |
| `eq`, `ne`, `lt`, `le`, `gt`, `ge` | A value comparable with the column |
| `like`, `ilike`, `notilike`, `match` | A string. Pattern and full-text behavior depend on the database |
| `in`, `notin` | A JSON array |
| `is`, `is_`, `is_not` | For example, JSON `null` |

Use exactly one group key per object. `and` and `or` take nonempty arrays of clauses or groups. `not` takes one clause or group.

```json
{"or":[{"name":"name","op":"eq","val":"Ada"},{"not":{"name":"id","op":"in","val":[2,3]}}]}
```

A bare list of clauses uses legacy behavior. Ordinary comparisons combine with OR, while each membership clause adds a separate filter. Prefer explicit groups when combining conditions.

## Filter related rows

`GET /api/Users/1/books?filter[title]=Dune` searches within the user's books. Follow [page links](Sorting-Pagination-and-Sparse-Fieldsets#interpret-counts) for additional matches. Dotted names such as `filter[books.title]` are unsupported. Use a [relationship URL](Relationships-and-Includes) for related records.

## Define a custom filter

To give `filter=` an application-specific meaning, add a class method to your model. The following method makes `GET /api/Users/?filter=Ad` select names beginning with `Ad`. It replaces JSON interpretation of `filter=` on this model.

```python
from safrs import jsonapi_filter_fields

# Inside User, with the import above at module level
@classmethod
@jsonapi_filter_fields("name")
def filter(cls, value):
    return cls._s_query.filter(cls.name.startswith(value, autoescape=True))
```

Declare every resource field inspected by `filter` or an overridden `_s_filter`. An undeclared hook is rejected. Use `@jsonapi_filter_fields()` only for a hook that reads no resource fields. A callable `filter` takes precedence over `_s_filter`.

Return an unpaginated SQLAlchemy query so SAFRS can apply scope, ordering and counts. Registered models require a composable query. Put mandatory visibility rules in [`_s_query_scope`](Access-Control), since users can omit `filter`. Replacing the complete `jsonapi_filter` strategy is a separate customization that takes responsibility for parsing and validating the query.

## Add a search action in Flask

For a Flask-SQLAlchemy model with a `query` property, add `from safrs import search, startswith` **inside the class body** before exposure. This attaches two optional POST [RPCs](RPC). Send the following bodies with the JSON:API content type.

| Path | Body |
| --- | --- |
| `/api/Users/search` | `{"meta":{"args":{"query":"Ad"}}}` |
| `/api/Users/startswith` | `{"meta":{"args":{"name":"Ad"}}}` |

`search` matches substrings in eligible columns. Use `"name:Ad"` to select the name column. Supply one field to `startswith`. These helpers start from the model query. If the application needs a tenant scope, use a scoped [collection filter](Access-Control) or explicitly enforce the scope in your own action.

See [filter limits](Configuration-Reference#request-limits) and [sorting](Sorting-Pagination-and-Sparse-Fieldsets).
