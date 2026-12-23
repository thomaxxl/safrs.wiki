# Validate incoming data

Send a JSON:API resource in `data` with the model's `type`, an `attributes` object and, for PATCH, the same string `id` as in the URL. Send only fields you want to change. Use [relationship endpoints](Relationships-and-Includes#change-a-relationship) for membership changes.

## Date and time values

Use these strings for mapped SQLAlchemy columns on both adapters.

| Column | Accepted input examples |
| --- | --- |
| `Date` | `"2024-02-29"` |
| `DateTime` | `"2024-02-29 01:02:03"` or `"2024-02-29 01:02:03.123456"` |
| `Time` | `"01:02:03"` or `"01:02:03.5"` |

Use a space between the date and time. Convert a client timestamp such as `2024-02-29T01:02:03Z` to your application's chosen time zone and accepted format before submitting. Invalid dates, separators or times return `400`.

Omitting a field on PATCH keeps its value. An explicit `null` can select a configured column default. Without a default it parses as `None` and is subject to database nullability.

## Choose a validation hook

| Rule | Where to implement it |
| --- | --- |
| Normalize one computed value | [`@jsonapi_attr(parser=..., validator=...)`](JSON-encoding-and-decoding) |
| Convert a mapped value | [SQLAlchemy column type](Column-Types) |
| Compare several attributes | [`_s_post` or `_s_patch`](HTTP-Methods#customize-a-write) |
| Validate a named action's arguments | [RPC method](RPC) |
| Enforce uniqueness or a foreign key | Database constraint |

Raise `safrs.ValidationError` for an invalid application value. Keep its message safe to display. Invalid [filter arguments](JsonApi-filtering), invalid typed attributes and oversized integer IDs can return `400`. FastAPI may reject a malformed document with `422` before a model hook runs. See [error handling](Content-Types-and-Errors).
