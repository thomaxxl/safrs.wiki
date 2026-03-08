# Column Types

- Applies to: Flask and FastAPI
- Best example: [`examples/mini_examples/ex02_column_type.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex02_column_type.py)
- Related pages: [Serialization and `jsonapi_attr`](JSON-encoding-and-decoding), [OpenAPI / Swagger Customization](Custom-Documentation)

Custom SQLAlchemy column types are useful when you want validation and serialization behavior tied closely to a field type.

Example:

- [`examples/mini_examples/ex02_column_type.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex02_column_type.py) validates email values through a custom `TypeDecorator`.

Use this when a field has type-specific validation or formatting requirements that should live with the SQLAlchemy column itself.
