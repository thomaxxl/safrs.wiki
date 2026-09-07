# SAFRS

SAFRS exposes SQLAlchemy models as a JSON:API service and generates API documentation for the exposed resources.

- Applies to: Flask and FastAPI
- Simple examples: [`examples/mini_app.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_app.py), [`examples/mini_fastapi_app.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_fastapi_app.py)
- Related pages: [Installation](Installation), [Quickstart (Flask)](API-Creation), [Quickstart (FastAPI)](Quickstart-FastAPI), [Examples](Examples)

## Choose your path

- Start with [Quickstart (Flask)](API-Creation) if you want to use Flask.
- Start with [Quickstart (FastAPI)](Quickstart-FastAPI) if you want the experimental FastAPI adapter and FastAPI-native docs.

## Core topics

- [JSON:API Basics](API-Functionality) for the endpoint model SAFRS creates for each exposed resource.
- [Relationships and Includes](Relationships-and-Includes) for relationship URLs, `include`, and hidden relationships.
- [Filtering](JsonApi-filtering) for `filter[attribute]`, JSON `filter=...`, and customization hooks.
- [Sorting, Pagination, and Sparse Fieldsets](Sorting-Pagination-and-Sparse-Fieldsets) for `sort`, `page[...]`, `fields[...]`, and `exclude`.
- [Content Types and Errors](Content-Types-and-Errors) for JSON:API media types, error envelopes, and common status codes.
- [Bulk Requests](Bulk-Requests) for collection requests that send multiple resource objects in one payload.

## Customization topics

- [Customization](Customization) is the hub page for serialization, methods, decorators, docs generation, and configuration.
- [RPC / Custom Methods](RPC) covers `@jsonapi_rpc` methods.
- [Security and Access Control](Access-Control) covers decorators, permission hooks, and auth-related examples.
- [Lightweight Authorization Registry](Authorization-Registry) documents optional SQL-backed row and field grants.

## Advanced topics

- [Stateless Endpoints / JABase](Instances-without-a-SQLAlchemy-model)
- [Performance](Performance)
- [Existing Databases (Legacy)](Exposing-Existing-Databases)
- [Docker / Deployment](Docker)
- [Troubleshooting](Troubleshooting)

## Notes on framework status

- Flask is still the main documented path and the reference behavior.
- FastAPI support exists in the repository and is documented here, but it should still be treated as experimental unless the maintainer says otherwise.
