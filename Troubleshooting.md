# Troubleshoot a SAFRS API

Start with a GET of the collection and a single known ID. Add filters, includes and fieldsets one at a time. Use `curl -i` to inspect headers and status. Add `-g` for literal square brackets or use `-G --data-urlencode` for query values.

## Startup and routes

| Symptom | Check |
| --- | --- |
| Import fails or a keyword is unknown | Check the active Python environment and [installed SAFRS version](Installation). Use [3.3 options](Upgrading-to-3-3) only with a matching package |
| `No module named 'fastapi'` or the SAFRS adapter requests FastAPI | Run `python -m pip install "safrs[fastapi]"` with the server's interpreter. For an editable checkout use `python -m pip install -e ".[fastapi]"`. Add the [extra](Installation#choose-an-adapter) to deployment requirements too |
| Model absent from docs | Call `api.expose_object(Model)` before serving requests. On Flask use the app context. Reload the generated [schema](Custom-Documentation) |
| Collection returns 404 | Check the prefix and table name. The quickstarts expose `/api/Users/` with resource type `User` |
| Wrong database or missing session | Bind `app_db` explicitly, use `current_session()` and check [session ownership](Transactions-and-Sessions) |
| Browser fails but curl works | Inspect the OPTIONS preflight, origin and allowed headers in [CORS](CORS) |

## Legacy BaseQuery imports

Flask-SQLAlchemy 3.0 renamed `BaseQuery` to `Query`. An older import can stop the server at startup even when the name is used only in an annotation. For a type hint that uses ordinary SQLAlchemy query methods, replace `from flask_sqlalchemy import BaseQuery` with the following import.

```python
from sqlalchemy.orm import Query as BaseQuery
```

Existing `BaseQuery` annotations can stay as written. Change qualified annotations such as `flask_sqlalchemy.BaseQuery` to the local name `BaseQuery`. If the code needs Flask-specific methods such as `get_or_404()`, use `from flask_sqlalchemy.query import Query as BaseQuery` with Flask-SQLAlchemy 3.x.

## Unexpected responses

| Symptom | Check |
| --- | --- |
| POST succeeds but an update is absent | Check [upsert settings](HTTP-Methods), client-generated IDs and manual transaction ownership |
| Write rejected after the handler ran | Authorize the returned representation. Check commit errors and [grants](Authorization-Registry) |
| A resource PATCH with relationships fails | Remove unchanged linkage and use [relationship PATCH](Relationships-and-Includes#resource-patch-and-relationship-patch) to change membership |
| Related data looks empty | Request `include=books` or fetch `/Users/1/books` under your API prefix. Check target visibility and paging |
| An include works but the relationship URL returns 400 | On Flask with SQLite, check for [a dynamic relationship with a default order](Performance#dynamic-collections) |
| Count differs from the number on screen | Check [which total the route returns](Sorting-Pagination-and-Sparse-Fieldsets#interpret-counts), `links.next` and the [row scope](Access-Control) |
| Filter rejected | Check typed values, readable mapped fields and [custom filter declarations](JsonApi-filtering) |
| A large request fails | Check [body, nesting, include and batch limits](Configuration-Reference#request-limits) |

For other failures, look up the [status code](Content-Types-and-Errors) and review [server logs](Debug-Logs).
