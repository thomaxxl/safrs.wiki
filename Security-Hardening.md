# Security Hardening

SAFRS applies authorization and resource limits at the complete request
boundary. Your application still supplies identity and policy logic through
Flask decorators and `_s_check_perm`, or through FastAPI dependencies.

## Authorization behavior

- Caller-dependent `_s_check_perm` results are evaluated per request and are
  not cached between callers. POST rechecks writable fields on the initialized
  instance before persistence.
- Relationship methods are restricted by the relationship, parent model, and
  target model `http_methods`. The same target restrictions apply to nested
  creates and updates and to ORM cascade deletes.
- A related model's authorization protects direct relationship requests,
  parent `include` traversal, nested writes, cascades, and relationship
  responses.
- Flask `HEAD` uses the `GET` policy unless `method_decorators` contains an
  explicit `head` policy.
- Flask POST and PATCH apply the `GET` policy before returning a resource
  representation. If the caller may write but not read the result, SAFRS rolls
  back the write and returns the authorization error.
- Disabled Flask operations return `405 Method Not Allowed`. Decorator order is
  deterministic and duplicate decorator objects run once.

POST upserts keep their create-or-update semantics. Existing ids use the
explicit Flask `upsert` policy or fall back to the `patch` policy; new ids use
the POST policy. If another transaction inserts the id after the precheck, the
request returns `409 Conflict` instead of updating that row. See [Upserts](Upserts).

## Request limits

| Setting | Default | Scope |
| --- | ---: | --- |
| `DEFAULT_PAGE_LIMIT` | `250` | Page size when omitted |
| `MAX_PAGE_LIMIT` | `1000` | Collection and relationship page size |
| `MAX_BULK_ITEMS` | `1000` | Bulk documents and relationship arrays |
| `MAX_INCLUDE_DEPTH` | `5` | Segments in one include path |
| `MAX_INCLUDE_PATHS` | `25` | Include paths, after expanding `+all` |
| `MAX_INCLUDED_RESOURCES` | `1000` | Resources in the top-level `included` array |

For Flask, set these values in `app.config` before constructing `SafrsApi`.
Configuration is resolved per Flask application, including values supplied to
SAFRS initialization, so apps in the same process do not inherit each other's
limits. FastAPI reads the corresponding `SAFRS` class settings when the adapter
is constructed.

A non-positive complexity limit disables that individual cap. Keep positive
limits for any internet-facing API.

## Schema isolation

Flask operation ids, ALS resource lists, configuration, and Swagger
definitions are application-local. `swagger.json` copies only definitions
reachable from that API's paths, preventing schemas exposed by another Flask
application in the same process from appearing in the current app.

See also [Security and Access Control](Access-Control), [Relationships and Includes](Relationships-and-Includes), and [Configuration Reference](Configuration-Reference).
