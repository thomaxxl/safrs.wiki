# Add a custom action with jsonapi_rpc

Use an RPC for a named operation that does not fit ordinary [CRUD](API-Functionality). Import `jsonapi_rpc` from `safrs` and add these methods to the `User` class in either quickstart. Expose the model as usual.

```python
@classmethod
@jsonapi_rpc(http_methods=["POST"])
def format_name(cls, name: str):
    """
    description: Trim a name
    args:
        name: Ada
    """
    if not isinstance(name, str):
        from safrs import ValidationError
        raise ValidationError("Expected a text name")
    return name.strip()

@jsonapi_rpc(http_methods=["GET"])
def greeting(self, prefix="Hello"):
    return f"{prefix}, {self.name}"
```

A class method uses the collection URL. An instance method uses a resource ID. On a fresh quickstart database these calls return `"Ada"` and `"Hi, Ada"` under `meta.result`.

```bash
curl -sS "$API/Users/format_name" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"meta":{"args":{"name":"  Ada  "}}}'
curl -sS "$API/Users/1/greeting?prefix=Hi"
```

## Pass arguments

| Mode | Input |
| --- | --- |
| GET | Query parameters. The request body is ignored |
| POST, the default | An object in `meta.args` |
| POST with `valid_jsonapi=False` | A JSON object such as `{"name":"Ada"}` at the top level |

GET values arrive as strings. Convert and validate them in your method. SAFRS reserves `include`, `sort`, `filter`, `filter[...]`, `fields[...]` and `page[offset]`, `page[limit]`, `page[number]`, `page[size]`. Avoid those names for arguments.

SAFRS binds keyword arguments to the Python signature. Python defaults apply to omitted arguments. Missing required arguments, unexpected arguments without `**kwargs` and malformed envelopes can return `400`. Type annotations and docstring examples do not validate inputs. Raise `safrs.ValidationError` for an invalid value.

## Return a result

| Return value | Default response |
| --- | --- |
| One model instance | Resource in `data` |
| Nonempty list, tuple or set of model instances | Resources in `data` |
| Scalar, ordinary dictionary, empty list or other list | Value in `meta.result` |
| `None` | Empty `meta` |
| `{"data": []}` | Explicit empty resource collection |

SAFRS unwraps `SAFRSFormattedResponse` and recognizes dictionaries containing `data`, `meta`, `errors`, `included`, `links` or `jsonapi` as documents. Use those keys deliberately. This handling also precedes raw mode. Other raw-mode values are encoded directly. See [a service without a mapped table](Instances-without-a-SQLAlchemy-model).

SAFRS checks recognizable resource results. Your code must authorize custom queries, side effects and any values copied into a plain dictionary or string. Use [the request session](Transactions-and-Sessions) for writes. [Registered models](Authorization-Registry) cannot own RPCs.

For [generated documentation](Custom-Documentation), supply YAML `description` and `args` before a `---` separator in the docstring. Keep examples consistent with the Python signature. See the [RPC example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py).
