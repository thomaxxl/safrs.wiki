# Content Types and Errors

- Applies to: Flask and FastAPI
- Best sources: [`safrs/request.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/request.py), [`safrs/errors.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/errors.py), [`tests/test_fastapi_error_handling.py`](https://github.com/thomaxxl/safrs/blob/master/tests/test_fastapi_error_handling.py)
- Related pages: [Filtering](JsonApi-filtering), [Troubleshooting](Troubleshooting), [Input Validation](Input-Validation)

## JSON:API media type

SAFRS uses the JSON:API media type:

```text
application/vnd.api+json
```

The FastAPI adapter uses a dedicated JSON:API response class for this media type.

## When `application/json` is tolerated

Current request parsing also tolerates `application/json` in some paths, but JSON:API is the canonical documented content type.

## Unsupported media types

The documented behavior for unsupported or malformed media-type negotiation is `415 Unsupported Media Type`.

The FastAPI adapter also includes `415` in its generated error response documentation.

## Validation and malformed input

Common failure responses include:

- `400` for SAFRS validation failures such as invalid filters or invalid payloads
- `422` for request-shape validation errors in the FastAPI adapter

## JSON:API error document shape

Errors are returned as JSON:API-style error documents:

```json
{
  "errors": [
    {
      "status": "400",
      "detail": "..."
    }
  ]
}
```

## Common status codes

- `400` bad request / validation error
- `404` missing resource
- `409` constraint or relationship conflict
- `415` unsupported media type
- `422` request validation error
- `500` internal server error

## Relationship and constraint conflicts

Relationship updates can fail with `409 Conflict` when database constraints or relationship rules are violated.

The FastAPI tests specifically assert a JSON:API `409` response for relationship-update conflicts.

## Integer overflow on ids

Large ids that cannot be represented by the target database type are handled as validation failures. The repository contains explicit tests for integer overflow behavior.
