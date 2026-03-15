# OpenAPI / Swagger Customization

- Applies to: Flask and FastAPI
- Best examples: [`examples/mini_examples/ex12_swagger.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py), [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)
- Related pages: [Customization](Customization), [Column Types](Column-Types), [Quickstart (FastAPI)](Quickstart-FastAPI)

## Flask docs generation basics

Classic SAFRS generates Swagger/OpenAPI documentation as part of the Flask integration.

Useful customization areas include:

- model docstrings
- RPC docstrings
- `custom_swagger`
- custom prefixes and spec URLs

## Model and RPC docstrings

SAFRS reads structured information from docstrings. A minimal model docstring can provide a description:

```python
class User(SAFRSBase, db.Model):
    """
    description: My User description
    """
```

RPC methods can also document arguments in their docstrings:

```python
@jsonapi_rpc(http_methods=["POST"])
def add_order(cls, **kwargs):
    """
    args :
        product_id : 1
    """
```

Rules:

- SAFRS reads only the part of the docstring before `---`
- YAML mappings become structured OpenAPI metadata
- plain text docstrings become the operation description
- `args:` drives RPC request-body examples and JSON:API `meta.args` schemas
- `parameters:` lets you add explicit OpenAPI parameters

For `valid_jsonapi=False` RPC methods, the generated request body is documented as a raw JSON object instead of `{"meta": {"args": ...}}`.
Flask Swagger/OpenAPI also advertises `application/json` request/response media types for those raw-JSON RPC methods.

## `custom_swagger`

`examples/mini_examples/ex12_swagger.py` loads a JSON fragment and merges it into the generated Flask spec:

```python
with open(Path(__file__).parent / "custom_swagger.json") as j_fp:
    custom_swagger = json.load(j_fp)

api = SafrsApi(app, host=host, port=port, prefix=api_prefix, custom_swagger=custom_swagger)
```

This is the main Flask-era hook for changing top-level schema content such as titles, security definitions, and descriptions.

## Prefix and spec URL customization

`examples/mini_examples/ex13_prefix.py` shows how to move the docs/spec under a custom prefix:

```python
api_spec_url = "/my_swagger"
api = SafrsApi(app, host=HOST, port=PORT, prefix="/xx", swaggerui_blueprint=False, api_spec_url=api_spec_url)
```

`examples/mini_examples/ex14_flask_dispatch.py` goes further and mounts multiple SAFRS apps under different prefixes with `DispatcherMiddleware`.

## Column and attribute schema metadata

You can also influence generated schema details on fields and computed attributes:

- `swagger_type`
- `swagger_format`
- `sample`

See [Column Types](Column-Types) and `examples/demo_geoalchemy.py` for concrete field-level metadata.

## FastAPI note

FastAPI owns the final OpenAPI document in the FastAPI adapter.

That means:

- use FastAPI app settings such as `title`, `description`, `docs_url`, and `openapi_url`
- SAFRS contributes routes, tags, and JSON:API-aware schemas to that OpenAPI document
- Flask-only `custom_swagger` merge behavior does not map one-to-one to the FastAPI adapter

In other words, customize Flask docs through SAFRS, but customize FastAPI docs through FastAPI first.

## Examples

- [`examples/mini_examples/ex12_swagger.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py)
- [`examples/mini_examples/ex13_prefix.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex13_prefix.py)
- [`examples/mini_examples/ex14_flask_dispatch.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex14_flask_dispatch.py)
