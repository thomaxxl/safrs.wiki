# Troubleshooting

- Applies to: Flask and FastAPI
- Best sources: [`tests/test_fastapi_error_handling.py`](https://github.com/thomaxxl/safrs/blob/master/tests/test_fastapi_error_handling.py), [`tests/test_get_instance_overflow.py`](https://github.com/thomaxxl/safrs/blob/master/tests/test_get_instance_overflow.py), [`tmp/README.md`](https://github.com/thomaxxl/safrs/blob/master/tmp/README.md)
- Related pages: [Installation](Installation), [Content Types and Errors](Content-Types-and-Errors), [Debug Logs](Debug-Logs)

## Common startup problems

- missing FastAPI or uvicorn dependencies for FastAPI examples
- running the wrong example without its extra dependencies
- stale assumptions about docs paths (`/docs`, `/openapi.json`, `/swagger.json`)

## Common request problems

- `415 Unsupported Media Type`
- `400` validation failures
- `422` request-shape validation failures in FastAPI
- `409` relationship or constraint conflicts

## Integer overflow on ids

The test suite explicitly covers integer-overflow handling for ids. If you see failures around oversized ids, treat them as validation issues rather than silent coercions.

## If docs do not show newly exposed models

In dynamic setups, schema caches can matter. The FastAPI adapter explicitly resets `app.openapi_schema` after route registration; if your docs still look stale, verify when the models were exposed.

## Logging tips

Use server-side logs for debugging details and keep client-facing error payloads JSON:API-shaped and production-safe.
