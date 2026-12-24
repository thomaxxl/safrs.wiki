# Choose an example

Start with the [Flask](API-Creation) or [FastAPI](Quickstart-FastAPI) quickstart for matching models and [requests](API-Functionality). For a larger example, use the [source checkout](Installation#run-the-repository-examples) and choose a file below.

| Task | Example | Guide |
| --- | --- | --- |
| Expose one model | [Flask](https://github.com/thomaxxl/safrs/blob/master/examples/mini_app.py) or [FastAPI](https://github.com/thomaxxl/safrs/blob/master/examples/mini_fastapi_app.py) | [Model settings](SAFRSBase) |
| Connect users and books | [Relationship mapping](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex04_relationship.py) | [Includes and linkage](Relationships-and-Includes) |
| Add a computed field | [Attribute example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex03_jsonapi_attr.py) | [Computed inputs and outputs](JSON-encoding-and-decoding) |
| Add a search action | [Search helper](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex11_search.py) | [Filter syntax and custom hooks](JsonApi-filtering) |
| Expose custom actions | [RPC inputs and results](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py) | [RPC](RPC) |
| Expose a service without a table | [JABase example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex10_jabase.py) | [Service endpoints](Instances-without-a-SQLAlchemy-model) |
| Grant access to one row and field | [SQL grants](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex17_authorization_registry.py) | [Authorization registry](Authorization-Registry) |
| Customize Flask documentation | [Swagger metadata](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py) | [Schema customization](Custom-Documentation) |
| Try an admin client with sample data | [Northwind with FastAPI](https://github.com/thomaxxl/safrs/tree/master/examples/docker_fastapi_demo) | [Docker demo](Docker) |

Example URLs and prefixes vary by app. Check the generated documentation for that example before reusing a request. Supply your own [authentication](Access-Control) before exposing any sample outside a local environment.

## Playbook and API design skill

Follow the [SAFRS playbook](https://github.com/thomaxxl/safrs/tree/master/safrs_playbook) to run the FastAPI, SQLite and React-admin starter. Keep it on localhost because it has no authentication. From a 3.3.0 source checkout with Python 3.12 and Node 24, run the following commands.

```bash
cd safrs_playbook/starter
./setup.sh
./run.sh
```

Setup uses the checkout's SAFRS with the FastAPI extra. For a standalone copy, point `SAFRS_SOURCE` at the absolute path of your checkout or wheel when running setup. See the [starter quickstart](https://github.com/thomaxxl/safrs/blob/master/safrs_playbook/docs/quickstart.md). Open the [admin app](http://127.0.0.1:5173/) and choose **Orders → Office supplies**.

1. Follow [the relationship requests](https://github.com/thomaxxl/safrs/blob/master/safrs_playbook/docs/relationships.md). The list includes `customer` for the name. The detail page also includes `lines.product`. For a longer order, page through `/api/Order/1/lines` using [`links.next`](Sorting-Pagination-and-Sparse-Fieldsets).
2. Compare the [computed total and submit action](https://github.com/thomaxxl/safrs/blob/master/safrs_playbook/docs/extensions.md). The sample starts at 1,100 cents. **Submit order** calls `POST /api/Order/1/submit`. Refresh to see the saved status.
3. Inspect the [generated client schema](https://github.com/thomaxxl/safrs/blob/master/safrs_playbook/docs/admin-yaml.md) at `/ui/admin/admin.yaml`. The starter serves OpenAPI at `/jsonapi.json`. The [FastAPI quickstart](Quickstart-FastAPI) uses the default `/openapi.json`.
4. See how [validation errors](https://github.com/thomaxxl/safrs/blob/master/safrs_playbook/docs/errors.md) attach to individual inputs and preserve unsaved changes when the API rejects a write.

For a design review, open the [SAFRS API design skill](https://github.com/thomaxxl/safrs/blob/master/skills/safrs-api-design/SKILL.md). To use it in another Codex project, copy the entire [`safrs-api-design` folder](https://github.com/thomaxxl/safrs/tree/master/skills/safrs-api-design) into that project's `.agents/skills/` directory. Try this prompt with the starter open.

> $safrs-api-design Review how Order.lines is loaded. Show how to edit one line without replacing the other pages, and explain which permissions Order.submit needs.
