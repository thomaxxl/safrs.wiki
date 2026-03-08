# Docker / Deployment

- Applies to: Flask demo container in the current repository
- Best source: [`examples/docker_sqlite_demo/README.md`](https://github.com/thomaxxl/safrs/blob/master/examples/docker_sqlite_demo/README.md)
- Related pages: [Examples](Examples), [CORS](CORS)

## What exists today

The repository contains a SQLite-only demo container under:

- [`examples/docker_sqlite_demo`](https://github.com/thomaxxl/safrs/tree/master/examples/docker_sqlite_demo)

## Quick start

```bash
cd examples/docker_sqlite_demo
docker compose up --build
```

Then open:

- API docs: `http://localhost:1237/api/`
- swagger JSON: `http://localhost:1237/api/swagger.json`

## Files in that demo

- `demo_app.py`
- `demo_wsgi.py`
- `entrypoint.sh`
- `docker-compose.yml`
- `Dockerfile`

## Practical note

The demo is SQLite-first and intended for a simple local containerized run, not as a claim that every production deployment should look the same.
