# Build an API with SAFRS

SAFRS exposes SQLAlchemy models as JSON:API resources. Define your models and relationships, then call `api.expose_object(Model)` for each public resource. The generated API includes CRUD routes, query parameters and interactive documentation.

This guide covers SAFRS 3.3. See [Upgrading from 3.2](Upgrading-to-3-3) for changes that affect existing applications.

## Get started

1. [Install SAFRS](Installation) and choose [Flask](API-Creation) or [FastAPI](Quickstart-FastAPI). The FastAPI adapter is experimental.
2. [Create, fetch and edit a record](API-Functionality) using the same sample model on either adapter.
3. [Add a relationship](Relationships-and-Includes) and fetch related records in one request.

## Choose a feature

| I want to… | Use |
| --- | --- |
| Browse rows or expose a read-only view | [Mapped models](SAFRSBase) and [existing tables](Exposing-Existing-Databases) |
| Search records and follow page links | [Filters](JsonApi-filtering), [sorting and pagination](Sorting-Pagination-and-Sparse-Fieldsets) |
| Fetch a related collection efficiently | [Relationship routes and includes](Relationships-and-Includes), [loading strategies](Performance) |
| Add a computed field or accept a write-only value | [`@jsonapi_attr`](JSON-encoding-and-decoding) |
| Run a named action on a resource or collection | [`@jsonapi_rpc`](RPC) |
| Create multiple records | [Bulk POST](Bulk-Requests) |
| Restrict rows, fields or operations | [Access control](Access-Control), [SQL grants](Authorization-Registry) |
| Manage commits and database sessions | [Transactions and sessions](Transactions-and-Sessions) |
| Adjust limits, examples or generated docs | [Configuration](Configuration-Reference), [OpenAPI and Swagger](Custom-Documentation) |
| Diagnose rejected requests or unexpected results | [Troubleshooting](Troubleshooting), [client compatibility](Compatibility) |

Browse the [example applications](Examples), [choose a customization](Customization) or look up [model hooks](SAFRSBase-Customization).
