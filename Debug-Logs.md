# Diagnose requests with logs

Set `LOGLEVEL` before importing SAFRS. For example, run the [Flask quickstart](API-Creation) locally with verbose logging.

```bash
LOGLEVEL=DEBUG python -m flask --app flask_app run --port 5000
```

Named levels include `DEBUG`, `INFO`, `WARNING`, `ERROR` and `CRITICAL`. Flask debug settings can also enable verbose logging. Change the SAFRS logger directly after initialization when needed.

```python
import logging
import safrs

safrs.log.setLevel(logging.INFO)
```

Reproduce the request with a small payload and correlate the method, URL, status and request ID with application logs. Omit credentials, request bodies and sensitive query values from shared reports.

SAFRS redacts many framework errors even at DEBUG. Changing the log level does not make configured [documentation protection](Custom-Documentation) public. Your own exception messages, SQL logging, server tracebacks and middleware can still reveal data. Return only [public error details](Content-Types-and-Errors) to clients.
