# Computed and write-only attributes

Use `@jsonapi_attr` to add a resource attribute without adding a mapped column. Import `jsonapi_attr` from `safrs`, then add these methods to the `User` class in either [quickstart](Home#get-started).

```python
@jsonapi_attr(description="Uppercase name", swagger_type="string")
def display_name(self) -> str:
    return self.name.upper()

@jsonapi_attr(
    write_only=True,
    swagger_type="string",
    parser=str.strip,
    validator=lambda value: 1 <= len(value) <= 80,
)
def rename(self):
    return None

@rename.setter
def rename(self, value):
    self.name = value
```

After restarting the example, try a PATCH with a padded name.

```bash
curl -sS -X PATCH "$API/Users/1/" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"User","id":"1","attributes":{"rename":"  Lin  "}}}'
```

Expect `name` to be `"Lin"` and `display_name` to be `"LIN"`. The write-only input `rename` is omitted. This example still exposes the underlying `name` column. To make the setter the only way to change a value, restrict direct access to its backing column too.

## Read and write rules

- A getter alone or `read_only=True` makes the field read-only. Direct Python assignment raises `AttributeError`. Omit these fields on writes. A PATCH may echo an unchanged, authorized computed value.
- A setter makes a computed attribute writable unless explicitly read-only. `write_only=True` omits the field from responses. Keep sensitive backing values out of other getters, examples and logs.
- On API input, SAFRS calls the optional `parser(value)`, then `validator(parsed_value)`, then the setter. Without a parser the input retains its JSON type. Return `False` from the validator to reject the value. `TypeError` or `ValueError` from these hooks becomes a validation error.
- Metadata survives getter and setter overrides. Inherited attributes follow Python's method resolution order. For [schema descriptions](Custom-Documentation), supply decorator arguments or YAML in the getter docstring before `---`. Explicit arguments take precedence.

## Customize the whole attributes object

Use `to_dict(self)` only for changes that span multiple fields. Start with `super().to_dict()` and preserve [field permissions](Access-Control) and [sparse fieldsets](Sorting-Pagination-and-Sparse-Fieldsets). A serializer that copies values directly can bypass those restrictions. The [authorization registry](Authorization-Registry) requires explicit review of custom serialization.

See [column types](Column-Types) for conversion at storage time and [input validation](Input-Validation) for date formats.
