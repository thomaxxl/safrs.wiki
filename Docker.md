# Docker / Deployment

- Applies to: current FastAPI demo container in the repository
- Best source: [`examples/docker_fastapi_demo/README.md`](https://github.com/thomaxxl/safrs/blob/master/examples/docker_fastapi_demo/README.md)
- Related pages: [Examples](Examples), [Quickstart (FastAPI)](Quickstart-FastAPI), [CORS](CORS)

The repository includes a containerized FastAPI demo that packages a SAFRS backend, a React admin frontend, nginx reverse proxying, and several small FastAPI example apps behind one origin. It is primarily a local demo and validation environment, not a production deployment recipe.

## What exists today

The current containerized demo lives under:

- [`examples/docker_fastapi_demo`](https://github.com/thomaxxl/safrs/tree/master/examples/docker_fastapi_demo)

It includes:

- a Northwind-backed FastAPI SAFRS app
- a React admin frontend served through Vite
- nginx serving a small landing page and proxying the SPA and APIs
- additional FastAPI example apps exposed under their own URL prefixes

## Quick start

```bash
cd examples/docker_fastapi_demo
docker compose up --build
```

Then open:

- landing page: `http://localhost:8000/`
- admin app: `http://localhost:8000/admin-app/`
- FastAPI docs: `http://localhost:8000/docs`

## What the demo is good for

- validating SAFRS FastAPI behavior from a browser
- testing the React admin frontend against a live JSON:API backend
- demonstrating same-origin reverse proxying for frontend plus API
- exposing small example apps without running them separately on the host

## Practical note

This demo is intentionally convenient and self-contained. Use it as a working example and a validation harness, then adapt the pieces you need for your own deployment model.
