# Filtering

- Applies to: collection endpoints in Flask and FastAPI
- Best sources: [`docs/filtering.md`](https://github.com/thomaxxl/safrs/blob/master/docs/filtering.md), [`examples/mini_examples/ex06_filtering.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex06_filtering.py), [`examples/mini_examples/ex11_search.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex11_search.py)
- Related pages: [Sorting, Pagination, and Sparse Fieldsets](Sorting-Pagination-and-Sparse-Fieldsets), [Content Types and Errors](Content-Types-and-Errors), [RPC](RPC)

## Attribute filters: `filter[attribute]`

Use `filter[attribute]` for simple exact-value matching:

- `GET /Users/?filter[name]=John`
- `GET /Users/?filter[name]=John,Jane`

Behavior:

- CSV values become SQL `IN (...)`
- multiple `filter[...]` parameters are combined with `AND`
- `id` is treated as a supported special case
- unknown attributes are rejected

## JSON filter payload: `filter=...`

Use `filter=` with a JSON value when you need operators or boolean grouping.

Single-clause example:

```text
filter={"name":"name","op":"eq","val":"Author 0"}
```

Supported operators include:

- `eq`, `ne`
- `lt`, `le`, `gt`, `ge`
- `like`, `ilike`, `match`, `notilike`
- `in`, `notin`
- `is`, `is_`, `is_not`

## Grouped boolean filters

Grouped JSON filters are the clearest way to express boolean logic:

```text
filter={"and":[{"name":"age","op":"ge","val":18},{"name":"age","op":"lt","val":65}]}
```

```text
filter={"or":[{"name":"name","op":"eq","val":"Alice"},{"name":"name","op":"eq","val":"Bob"}]}
```

Rules:

- use one group key per object: `and`, `or`, or `not`
- `and` and `or` take arrays
- `not` takes a single nested clause

## Custom filtering hooks

You can customize filtering in three main ways:

1. implement a class method named `filter`
2. override `SAFRSBase._s_filter(...)`
3. provide a custom `jsonapi_filter` strategy

Example direction:

- [`examples/mini_examples/ex06_filtering.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex06_filtering.py)

Search-related examples:

- [`examples/mini_examples/ex11_search.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex11_search.py)

## Validation behavior

Invalid filters raise JSON:API validation errors. Common causes:

- invalid JSON in `filter`
- unknown attributes
- unknown operators
- malformed grouped filter structures

## URL encoding tip

Because grouped filters are JSON strings, URL-encode the value.

For `curl`, prefer:

```bash
curl --get --data-urlencode 'filter={"or":[{"name":"name","op":"eq","val":"Alice"}]}' ...
```
