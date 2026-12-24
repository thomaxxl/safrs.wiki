# Configuration reference

## Set values before constructing the API

For Flask, set values on the app before initializing `SafrsApi`. Each app keeps its own configuration.

```python
app.config.update(
    DEFAULT_PAGE_LIMIT=50,
    MAX_PAGE_LIMIT=200,
    RELATIONSHIP_LOAD_STRATEGY="auto",
)
```

For standalone FastAPI, set the shared defaults before constructing `SafrsFastAPI`. These values can affect other applications in the same process.

```python
import safrs

safrs.SAFRS.DEFAULT_PAGE_LIMIT = 50
safrs.SAFRS.MAX_PAGE_LIMIT = 200
safrs.SAFRS.RELATIONSHIP_LOAD_STRATEGY = "auto"
```

Use integers and real booleans. If you load settings from environment variables, convert them in your application. Flask app values take precedence over the app's initial SAFRS settings and shared defaults.

## JSON:API mode

Pass `jsonapi_mode="strict"` to `SafrsApi` or `SafrsFastAPI` to opt in per API. Otherwise Flask checks `app.config["SAFRS_JSONAPI_MODE"]` first. Both adapters use the `SAFRS_JSONAPI_MODE` environment variable as a fallback and default to `"legacy"`. The mode is set at construction. Review [request validation, relationship URLs and PATCH behavior](Compatibility) before switching.

## Request limits

| Setting | Default | What it controls |
| --- | ---: | --- |
| `DEFAULT_PAGE_LIMIT` | 250 | Page size when omitted |
| `MAX_PAGE_LIMIT` | 1,000 | Maximum page size, including related pages |
| `MAX_PAGE_OFFSET` | 2,147,483,648 | Largest page offset |
| `MAX_BULK_ITEMS` | 1,000 | Items in a bulk request or relationship array |
| `MAX_INCLUDE_DEPTH` | 5 | Segments in one include path |
| `MAX_INCLUDE_PATHS` | 25 | Requested paths, including expansion of `+all` |
| `MAX_INCLUDED_RESOURCES` | 1,000 | Resources in the top-level `included` array |
| `MAX_FILTER_LENGTH` | 16,384 | Characters in the built-in JSON filter |
| `MAX_FILTER_DEPTH` | 10 | Nesting of filter objects and arrays |
| `MAX_FILTER_CLAUSES` | 100 | Conditions in the JSON filter |
| `MAX_FILTER_VALUES` | 1,000 | Entries per filter array or comma-separated list |
| `MAX_BRACKET_FILTERS` | 25 | Distinct `filter[field]` entries |
| `MAX_SORT_TERMS` | 10 | Comma-separated sort terms |
| `MAX_AUTHORIZATION_SCAN` | 10,000 | Rows in a fallback authorization scan |
| `MAX_REQUEST_BODY_BYTES` | 1,048,576 | Request body in bytes |
| `MAX_JSON_DEPTH` | 20 | JSON payload depth |
| `MAX_REQUEST_RESOURCES` | 2,000 | Resource objects across a document |

Flask uses `MAX_REQUEST_BODY_BYTES` to set `MAX_CONTENT_LENGTH` only if the latter is unset. FastAPI installs a body limit on the app. A request can reach the byte or nesting limit before it reaches the batch limit.

## Relationship settings

| Setting | Default | Effect |
| --- | --- | --- |
| `OPTIMIZED_LOADING` | `True` | Plan eager loading for eligible includes |
| `RELATIONSHIP_LOAD_STRATEGY` | `"joined"` | Choose `"joined"`, `"selectin"` or `"auto"` |
| `DYNAMIC_INCLUDE_BATCHING` | `True` | Batch eligible dynamic one-to-many includes |
| `DEFAULT_INCLUDED` | `""` | Default include list for shared serialization |
| `INCLUDE_ALL` | `"+all"` | Expand direct relationships. Encode the plus as `%2B` in URLs |
| `ENABLE_RELATIONSHIPS` | `True` | Controls collection inclusion in the shared serializer |
| `BIG_QUERY_THRESHOLD` | 1,000 | Warning threshold for large dynamic relationship results |

See [Performance](Performance) for choosing loaders. Hide a relationship explicitly with [model settings](Relationships-and-Includes#which-methods-are-available). Loading options do not enforce permissions.

## Route and schema options

Set `prefix="/api"` on the adapter for a common path. For Flask, `OBJECT_ID_SUFFIX` defaults to `"Id"` for path parameter names. `RESOURCE_URL_FMT`, `INSTANCE_URL_FMT`, `RELATIONSHIP_URL_FMT`, `CLASSMETHOD_URL_FMT` and `INSTANCEMETHOD_URL_FMT` customize route templates. Keep placeholder order consistent with [the default templates](https://github.com/thomaxxl/safrs/blob/master/safrs/config.py).

For FastAPI, configure `relationship_item_mode`, `include_examples_in_openapi` and `docs_dependencies` on the adapter. See [documentation options](Custom-Documentation) and [session ownership](Transactions-and-Sessions).

[Model settings](SAFRSBase) control exposure and writes. [Logging settings](Debug-Logs) control diagnostic verbosity.
