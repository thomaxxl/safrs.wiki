# HTTP Methods and Hooks

- Applies to: Flask and FastAPI
- Best examples: [`examples/mini_examples/ex15_http_hook.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex15_http_hook.py), [`examples/demo_http_method.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_http_method.py)
- Related pages: [Endpoint Decorators](HTTP-Method-Decorators), [Customization](Customization), [Quickstart (FastAPI)](Quickstart-FastAPI)

## Restricting allowed methods with `http_methods`

You can restrict the CRUD methods SAFRS exposes with `http_methods`.

Examples:

```python
http_methods = {"GET", "POST"}
```

In the FastAPI adapter, `http_methods` affects both runtime behavior and generated OpenAPI operations.

## Hook overrides

Common hook points include:

- `_s_post`
- `_s_patch`

Example:

- [`examples/mini_examples/ex15_http_hook.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex15_http_hook.py)

## Read-only models

You can create read-only or partially writable models by restricting `http_methods` rather than overriding every individual operation.

## Relationship interaction

Relationship mutation behavior also depends on whether the parent model remains patchable. This is especially visible in the FastAPI adapter.

## FastAPI note

The FastAPI adapter explicitly reads `Model.http_methods`, documents the allowed operations, and gates routes accordingly.
