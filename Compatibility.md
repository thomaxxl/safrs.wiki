# Choose a JSON:API mode

SAFRS 3.3 defaults to **legacy** on Flask and FastAPI. Keep that mode for existing clients until you check how they read links and send updates. **Strict** mode implements selected behaviors from the [JSON:API 1.2 draft](https://jsonapi.org/format/1.2/). Both modes enforce access checks.

## Configure the API

Replace the API constructor in the appropriate quickstart before exposing models.

**[Flask](API-Creation)**

```python
api = SafrsApi(app, app_db=db, prefix="/api", host="127.0.0.1", port=5000,
               jsonapi_mode="strict")
```

**[FastAPI](Quickstart-FastAPI)**

```python
api = SafrsFastAPI(app, prefix="/api", app_db=database, session_factory=Session,
                   jsonapi_mode="strict")
```

An explicit `jsonapi_mode` takes precedence. Otherwise Flask checks `app.config["SAFRS_JSONAPI_MODE"]`, then both adapters fall back to the `SAFRS_JSONAPI_MODE` environment variable and finally `legacy`. Only `legacy` and `strict` are valid. Invalid settings raise `ValueError` at startup. Recreate the API after changing the mode because it affects route registration. Check `api.jsonapi_mode` to see the effective setting.

## Check client behavior

| Operation | Legacy | Strict |
| --- | --- | --- |
| GET a relationship's `links.self` | Full related resources. An unassigned to-one can return `404` | Resource identifiers. An unassigned to-one returns `200` with `data: null`. Use `links.related` for full records |
| Read a relationship without `include` | Inline `data` can be `null` or `[]` even when related rows exist | `data` can be absent until requested |
| PATCH a resource with relationship identifiers | Unchanged authorized linkage is accepted. A membership change returns `403` | Each supplied relationship replaces its membership in the same transaction as the attributes |
| POST with relationship identifiers | A missing target can go unnoticed. Verify the association | References must resolve to existing rows. A missing target returns `404` |
| Select fields | An empty fieldset can return all readable attributes. Relationships can remain visible | List relationship names as well as attributes. An empty fieldset suppresses both |
| Send JSON:API with a `charset` parameter or unsupported extension | Parameters can be accepted without effect | `415` for an invalid `Content-Type`, `406` when the only JSON:API choice in `Accept` is invalid |
| Use `?bogus=1` or `?sort=bogus` on a collection | Unknown parameters can be ignored. An unknown sort can fail on Flask and be ignored on FastAPI | Unknown reserved query families and unsupported sort fields return `400` |
| Supply a disabled client ID on POST | Can be ignored | `403` |
| Supply a conflicting resource type or PATCH ID | Can return `400` or `403` | `409` |
| Read the creation `Location` on FastAPI | Can differ from `links.self` by a trailing slash | Matches the resource link |

## Migrate a client

1. Send `application/vnd.api+json` without a charset. Use the supported query families `filter`, `sort`, `page`, `include` and `fields`. Strict mode reserves all-lowercase ASCII names on resource and relationship routes. [RPC arguments](RPC) are parsed separately.
2. Follow the [related link](Relationships-and-Includes#read-related-records) for records. Follow `links.next` even when a Flask relationship's [count fields](Sorting-Pagination-and-Sparse-Fieldsets#interpret-counts) equal the current page length.
3. Send only intentional edits. **Never copy a GET response or a single page of identifiers into PATCH.** A partial list can unlink rows in strict mode. See [atomic relationship updates](Relationships-and-Includes#resource-patch-and-relationship-patch).
4. Verify the [generated schema](Custom-Documentation) and actual response shapes. Clients should still handle both `400` and FastAPI's `422` for malformed requests. See [status codes](Content-Types-and-Errors) and the [upgrade guide](Upgrading-to-3-3).
