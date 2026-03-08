# Debug Logs

- Applies to: Flask and FastAPI
- Best sources: [`safrs/config.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/config.py), [`safrs/errors.py`](https://github.com/thomaxxl/safrs/blob/master/safrs/errors.py)
- Related pages: [Troubleshooting](Troubleshooting), [Content Types and Errors](Content-Types-and-Errors)

## Why log detail matters

Verbose logs are useful during development, but they can expose sensitive details in production.

## Debug vs production behavior

SAFRS error handling uses log-level driven debug behavior. In debug mode, errors may include more detail. In non-debug mode, client-visible messages are intentionally reduced.

## Where to configure it

Use application logging configuration and deployment log levels rather than relying on ad hoc prints.

## Practical guidance

- keep verbose tracebacks for local development
- avoid exposing internals to clients in production
- log server-side details that operators need, while returning JSON:API error documents to clients
