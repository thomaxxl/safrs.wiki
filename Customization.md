# Customization

- Applies to: Flask and FastAPI
- Best examples: [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py), [`examples/demo_pythonanywhere_com.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_pythonanywhere_com.py)
- Related pages: [Serialization and `jsonapi_attr`](JSON-encoding-and-decoding), [HTTP Methods and Hooks](HTTP-Methods), [Endpoint Decorators](HTTP-Method-Decorators), [OpenAPI / Swagger Customization](Custom-Documentation)

Use this page as a map to the main customization mechanisms in SAFRS.

## Serialization customization

Use [Serialization and `jsonapi_attr`](JSON-encoding-and-decoding) when you need to:

- override `to_dict`
- expose computed attributes
- add writable computed properties with setters
- document computed attrs with `description`, `default`, `swagger_type`, and `swagger_format`
- understand read-only vs writable `jsonapi_attr` request behavior
- hide attributes or relationships

## HTTP methods and hooks

Use [HTTP Methods and Hooks](HTTP-Methods) when you need to:

- restrict allowed CRUD methods with `http_methods`
- override `_s_post` or `_s_patch`
- implement hook-style behavior around writes

## Endpoint decorators and auth

Use [Endpoint Decorators](HTTP-Method-Decorators) and [Security and Access Control](Access-Control) when you need:

- decorators on model endpoints
- relationship-level decorators
- auth examples
- permission hooks such as `_s_check_perm`

## OpenAPI / Swagger customization

Use [OpenAPI / Swagger Customization](Custom-Documentation) for:

- custom swagger/openapi fragments
- docstring-driven docs
- prefix and dispatch customizations

## Column and relationship exposure

See:

- [Column Types](Column-Types)
- [Relationships and Includes](Relationships-and-Includes)
- [Serialization and `jsonapi_attr`](JSON-encoding-and-decoding)

## Configuration

See [Configuration Reference](Configuration-Reference) for pagination limits, relationship toggles, and config strategy.
