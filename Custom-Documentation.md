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

## Examples

- [`examples/mini_examples/ex12_swagger.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py)
- [`examples/mini_examples/ex13_prefix.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex13_prefix.py)
- [`examples/mini_examples/ex14_flask_dispatch.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex14_flask_dispatch.py)

## FastAPI note

FastAPI uses its own OpenAPI machinery. The SAFRS FastAPI adapter integrates with that system instead of using the Flask swagger generator directly.

That means:

- FastAPI docs live under `/docs`
- schema generation is OpenAPI-first
- Flask-only swagger customizations do not map one-to-one
