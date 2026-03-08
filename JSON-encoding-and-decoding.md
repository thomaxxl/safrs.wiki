# Serialization and `jsonapi_attr`

- Applies to: Flask and FastAPI
- Best examples: [`examples/mini_examples/ex01_to_dict.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex01_to_dict.py), [`examples/mini_examples/ex03_jsonapi_attr.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex03_jsonapi_attr.py)
- Related pages: [Customization](Customization), [Relationships and Includes](Relationships-and-Includes), [Column Types](Column-Types)

## Default serialization

By default, SAFRS serializes exposed SQLAlchemy model attributes and relationships into JSON:API resource documents.

## Overriding `to_dict`

Override `to_dict` when you want to customize the serialized attribute payload for a resource.

Example:

- [`examples/mini_examples/ex01_to_dict.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex01_to_dict.py)

## `jsonapi_attr`

Use `@jsonapi_attr` for computed attributes that should appear in the API.

This is the best fit when:

- the value is derived
- the field does not map directly to a stored column
- you want a cleaner per-attribute customization than a whole `to_dict` override

## Writable computed attributes

`@jsonapi_attr` also supports writable computed properties through setters.

See the `password` example in:

- [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)

## Hiding attributes and relationships

Relevant controls include:

- `exclude_attrs`
- `exclude_rels`
- `relationship.expose = False`

Examples:

- [`examples/mini_examples/ex05_secret_relationship.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex05_secret_relationship.py)
- [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)

## When to use which tool

- use `to_dict` when you want to reshape the serialized resource broadly
- use `@jsonapi_attr` when you want targeted computed attributes
- use exclusion controls when a field or relationship should not be public
