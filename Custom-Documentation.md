# Customize Swagger and OpenAPI

| Quickstart | Interactive UI | Machine-readable schema | Access checks |
| --- | --- | --- | --- |
| [Flask](API-Creation) | `/api/` | `/api/swagger.json` | [`docs_decorators`](HTTP-Method-Decorators) |
| [FastAPI](Quickstart-FastAPI) | `/docs` and `/redoc` | `/openapi.json` and `/swagger.json` | [`docs_dependencies`](FastAPI-Authorization) |

Configure documentation access separately from model access. The schemas can reveal route names, model fields and static examples. Protect any custom UI or schema route you add yourself.

## Document models and actions

- Add a YAML `description` in the model docstring. Use the part before `---` for structured metadata.
- For an [RPC](RPC), add `args` with example values and optionally `parameters` for explicit parameter documentation. Match method names, argument names, defaults and HTTP verbs. Raw RPCs use a plain object body.
- Set `User.name.property.columns[0].sample = "Ada"` before registration for a static column example. Built-in sample IDs and attributes use metadata without reading live rows.
- For [computed attributes](JSON-encoding-and-decoding), supply a return annotation or `swagger_type`, plus `description`, `swagger_format` and a non-sensitive `default` when useful. Check request and response schemas separately for read-only and write-only fields.

## Flask

Pass a dictionary to `custom_swagger` to merge metadata into Swagger. In the Flask app context, replace the original adapter construction with this code.

```python
api = SafrsApi(
    app, app_db=db, prefix="/api",
    custom_swagger={"info": {"title": "Directory", "version": "1.0"}},
)
```

For a different spec path, set `api_spec_url` without the `.json` extension. The built-in UI points to `swagger.json` under the prefix. Set `swaggerui_blueprint=False` and configure your own UI to load the custom URL. See [custom Swagger](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py) and [prefix configuration](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex13_prefix.py).

For API Logic Server clients, call `api.expose_als_schema(api_root="/api")` **after** registering the models. With the quickstart prefix, `GET /api/als_schema` returns JSON resource metadata and `GET /api/als_schema?yaml=1` returns YAML. This route uses the configured `docs_decorators`.

## FastAPI

Configure `title`, `description`, `docs_url` and `openapi_url` on `FastAPI(...)`. Register resources before exporting the schema. Pass `include_examples_in_openapi=False` to `SafrsFastAPI` to omit generated operation examples.

For more precise types in `included`, set `safrs.SAFRS.MAX_UNION_INCLUDED_TYPES` before constructing the adapter. The default `0` uses a generic schema. A positive value enables typed unions up to that number of eligible types. `safrs.SAFRS.DOCUMENT_RELATIONSHIPS` defaults to `True`. Documentation settings do not restrict access to data.

Check [relationship item routes](Relationships-and-Includes#which-methods-are-available) and [compatibility](Compatibility) when generating clients.
