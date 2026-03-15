# RPC / Custom Methods

- Applies to: Flask and FastAPI
- Best examples: [`examples/mini_examples/ex08_rpc.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py), [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)
- Related pages: [Customization](Customization), [HTTP Methods and Hooks](HTTP-Methods), [Examples](Examples)

## What this page covers

SAFRS supports JSON:API-style RPC endpoints through `@jsonapi_rpc`.

You can expose:

- class-level RPC methods
- instance-level RPC methods

## Class-level vs instance-level RPC

Class-level RPC methods live on the collection path, for example:

- `/Orders/add_order`

Instance-level RPC methods live on the instance path, for example:

- `/People/{id}/send_mail`

## Basic decorator shape

`ex08_rpc.py` shows the usual class-level pattern:

```python
@classmethod
@jsonapi_rpc(http_methods=["POST"])
def add_order(cls, **kwargs):
    return {}
```

## `valid_jsonapi=False`

If the endpoint is more service-like than resource-like, you can loosen the expected payload shape.

`ex10_jabase.py` uses:

```python
@jsonapi_rpc(http_methods=["POST"], valid_jsonapi=False)
def rpc(*args, a0=0, a1=1):
    return {"a0": a0, "a1": a1}
```

This is especially useful for `JABase` service endpoints.

## Argument source contract

SAFRS uses one shared RPC argument parser for Flask and FastAPI.

| Mode | GET | POST / PATCH / DELETE |
| --- | --- | --- |
| `valid_jsonapi=True` | query string only | `{"meta": {"args": {...}}}` |
| `valid_jsonapi=False` | query string only | raw JSON object |

Notes:

- GET ignores the request body.
- Reserved JSON:API transport params such as `include`, `fields[...]`, `filter[...]`, and `page[...]` are stripped before kwargs are passed to your method.
- Invalid payload shapes are client errors (`400`), not silent fallbacks.
- Missing or unexpected kwargs are validated against the Python function signature before the method is invoked.

## Return shape

By default, RPC results are normalized with this contract:

| Python return value | Response shape |
| --- | --- |
| existing JSON:API document | passed through |
| one SAFRS resource | `{"data": ...}` |
| list of SAFRS resources | `{"data": [...]}` |
| scalar / dict / list of scalars | `{"meta": {"result": ...}}` |
| `None` | `{"meta": {}}` |
| `valid_jsonapi=False` | raw JSON body |

For advanced cases, SAFRS also supports custom response helpers such as `SAFRSFormattedResponse`.

## Error contract

- argument binding mistakes such as missing required kwargs or unexpected kwargs return `400`
- explicit `ValidationError(...)` raised by your RPC method also returns `400`
- unhandled application errors still return `500`

Binding failures keep the signature detail in the error message, for example:

- `Invalid RPC args: missing a required argument: 'email'`
- `Invalid RPC args: got an unexpected keyword argument 'extra'`

If the method needs input validation, raise `ValidationError` directly instead of relying on a generic exception.

## Docstring contract

RPC metadata comes from the part of the docstring before `---`.

- YAML mappings become structured metadata
- plain text becomes the operation description
- `args:` is used for request-body examples and query/body documentation
- `parameters:` is used for explicit OpenAPI parameter entries

Example:

```python
@jsonapi_rpc(http_methods=["POST"])
def add_order(cls, product_id=1):
    """
    description: Create a new order
    args:
        product_id: 1
    parameters:
        - name: dry_run
          in: query
          type: boolean
          default: false
    ---
    Free-form text after the delimiter is ignored by the metadata parser.
    """
```

## Examples

- [`examples/mini_examples/ex08_rpc.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py)
- [`examples/demo_pythonanywhere_com.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_pythonanywhere_com.py)
- [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)

## FastAPI note

The FastAPI adapter also discovers and documents `@jsonapi_rpc` methods. See the FastAPI demo for working examples.
