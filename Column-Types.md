# Map column values

Use standard SQLAlchemy types for ordinary columns. SAFRS uses the mapped type's Python conversion when available. Send JSON booleans for booleans, numbers for numeric columns and [formatted strings](Input-Validation#date-and-time-values) for dates and times.

## Store JSON

For a database with native JSON support, use a SQLAlchemy `JSON` column. Send a JSON object or array directly, without serializing it into a string.

```python
from sqlalchemy import Column, JSON

# In the model
preferences = Column(JSON, nullable=True)
```

For a binary column, `from safrs.safrs_types import JSONType` provides a `TypeDecorator` that stores UTF-8 encoded JSON in a BLOB.

**Upgrading from 3.2** — SAFRS 3.3.0 can read supported legacy `JSONType` values and UTF-8 JSON in the same column. Reading a row leaves its bytes unchanged. Inserts and explicit writes to the column store UTF-8 JSON. SQL NULL stays SQL NULL. Supported rows need no bulk rewrite.

Back up the database and test reads on a copy. The legacy reader accepts JSON values stored with standard pickle protocols 0–5, including lists and dictionaries with string keys. It limits input to 16 MiB and nesting to 100 levels. Additional limits apply to operations, integer size and expanded values. Unsupported objects, cycles, non-finite numbers, malformed data and values over these limits raise `ValueError`. Check large or custom-encoded values separately.

Stop 3.2 readers before enabling 3.3 writes. Older readers cannot read the new format, so plan for data recovery if you roll back after writes begin. Native SQLAlchemy `JSON` columns are unaffected.

## Add custom conversion

- For input conversion before normal coercion, attach a callable `python_type` to the SQLAlchemy column. It receives the submitted non-null value. Raise `TypeError` or `ValueError` to reject it.
- Use a SQLAlchemy `TypeDecorator` with `process_bind_param` and `process_result_value` for storage conversion shared with other ORM users. If the mapped type has no concrete Python type, SAFRS passes the value through without further type conversion. Validate it in your column type or setter.
- For a different public representation, expose a [computed field](JSON-encoding-and-decoding) and hide the backing column. See [PostGIS geometry](Postgis-Geoalchemy2).

## Check the serialized value

The Flask JSON provider renders UUIDs as strings, binary data as hexadecimal strings and decimals as floating-point numbers. If decimal precision matters, expose a formatted string through a computed field. Check the generated [schema](Custom-Documentation) and a real response for each custom type before generating clients.
