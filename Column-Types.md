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

**Upgrading from 3.2** — older `JSONType` columns can contain pickled data. Back up the database, convert trusted historical values to JSON-compatible values in a separate migration and verify reads and writes before switching the application. The current decoder does not convert pickles automatically. Native SQLAlchemy `JSON` columns do not require this migration.

## Add custom conversion

- For input conversion before normal coercion, attach a callable `python_type` to the SQLAlchemy column. It receives the submitted non-null value. Raise `TypeError` or `ValueError` to reject it.
- Use a SQLAlchemy `TypeDecorator` with `process_bind_param` and `process_result_value` for storage conversion shared with other ORM users. If the mapped type has no concrete Python type, SAFRS passes the value through without further type conversion. Validate it in your column type or setter.
- For a different public representation, expose a [computed field](JSON-encoding-and-decoding) and hide the backing column. See [PostGIS geometry](Postgis-Geoalchemy2).

## Check the serialized value

The Flask JSON provider renders UUIDs as strings, binary data as hexadecimal strings and decimals as floating-point numbers. If decimal precision matters, expose a formatted string through a computed field. Check the generated [schema](Custom-Documentation) and a real response for each custom type before generating clients.
