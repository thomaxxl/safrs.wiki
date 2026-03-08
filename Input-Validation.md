# Input Validation

- Applies to: Flask and FastAPI
- Best sources: [`safrs/errors.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/errors.py), [`tests/test_fastapi_parity_semantics.py`](https://github.com/thomaxxl/safrs/blob/master/tests/test_fastapi_parity_semantics.py)
- Related pages: [Content Types and Errors](Content-Types-and-Errors), [Filtering](JsonApi-filtering), [Troubleshooting](Troubleshooting)

## Where validation happens

Validation can happen in several places:

- request parsing
- content-type handling
- filter parsing
- model constructors and hooks
- custom SQLAlchemy column types

## Error shapes

User-facing validation failures should appear as JSON:API error documents, not arbitrary plain JSON blobs.

## Common validation cases

- invalid JSON payloads
- invalid filters
- invalid ids
- custom validation errors raised by column types or hooks

## FastAPI note

The FastAPI adapter maps request-shape validation failures to JSON:API `422` responses.
