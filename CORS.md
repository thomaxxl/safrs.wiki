# CORS

- Applies to: Flask and FastAPI
- Best examples: [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py), [`examples/docker_sqlite_demo/demo_app.py`](https://github.com/thomaxxl/safrs/blob/master/examples/docker_sqlite_demo/demo_app.py)
- Related pages: [Security and Access Control](Access-Control), [Docker / Deployment](Docker)

## Where CORS can be handled

- framework middleware or extensions
- reverse proxies
- response-level header handling

## Flask

Flask examples in the repository use `Flask-Cors` to enable API CORS behavior.

## FastAPI

The FastAPI demo uses `CORSMiddleware`.

## Recommended default

Enable CORS as close to the application boundary as possible, and keep production policies narrower than local development defaults.
