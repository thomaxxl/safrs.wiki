# Upgrade an application from 3.2 to 3.3

Check the [installed version and source path](Installation) in the environment that serves the API. Use the same candidate build for all readers and writers. Review these items before switching existing clients or databases.

## Before opening existing data

- **Check stored JSON.** If you use `safrs.safrs_types.JSONType`, back up the database and test legacy reads on a copy. Supported values need no bulk rewrite. Stop 3.2 readers before allowing 3.3 writes and plan for rollback. See [column types](Column-Types#store-json). Native SQLAlchemy `JSON` is unaffected.
- **Choose the adapter.** Flask applications can keep `safrs`. FastAPI applications should change the dependency to `safrs[fastapi]` before regenerating their lockfile and rebuilding deployment images. The base package requires SQLAlchemy `>=2.0.48` and Flask-SQLAlchemy `>=3.1.1`. The [FastAPI extra](Installation#choose-an-adapter) adds `fastapi[standard]>=0.135.1`.
- **Review session ownership.** For FastAPI use a fresh synchronous `session_factory` and `current_session()`. A tracked write to a concrete model with `db_commit=False` disables automatic commit for the request. See [sessions](Transactions-and-Sessions).

## Review application code

If a Flask module still imports `flask_sqlalchemy.BaseQuery`, see [updating legacy type hints](Troubleshooting#legacy-basequery-imports).

1. Declare every field used by a custom `filter` or `_s_filter` with [`@jsonapi_filter_fields`](JsonApi-filtering#define-a-custom-filter). Check sorting against field visibility.
2. On FastAPI move cross-resource checks into [operation policies](FastAPI-Authorization). Ordinary route dependencies stay local. Replace Flask-style model decorators. On Flask check [HEAD and upsert permissions](HTTP-Method-Decorators).
3. Verify that callers may read the resources returned by writes. An existing-row POST upsert needs update permission. Check [row scopes](Access-Control) with counts, includes and related pages. Protect the documentation separately if needed.
4. Check [computed fields](JSON-encoding-and-decoding) for a setter, parser, validator and read/write visibility. Regenerate clients after comparing the [request and response schemas](Custom-Documentation).
5. Check [RPCs](RPC) for keyword argument names, `meta.args` on POST, query-only GET arguments and results under `data` or `meta.result`.

## Review client requests

- The default maximum page size is now **1,000**, down from 100,000. The default page remains 250. Follow [page links](Sorting-Pagination-and-Sparse-Fieldsets) and check [limits](Configuration-Reference#request-limits) for bulk writes, bodies, filters and includes.
- Send [dates and times](Input-Validation#date-and-time-values) in the accepted formats. Use a space between the date and time.
- Keep [legacy mode](Compatibility) while upgrading clients. A resource PATCH with missing targets or changed linkage rejects the entire update. Use the [relationship endpoint](Relationships-and-Includes#change-a-relationship) for membership changes.
- Handle [adapter differences](Compatibility), including FastAPI `422` responses and one-item [bulk results](Bulk-Requests).

## Enable strict mode separately

Before setting `jsonapi_mode="strict"`, check that clients send only intentional edits. In strict mode a [resource PATCH](Relationships-and-Includes#resource-patch-and-relationship-patch) replaces each supplied relationship together with the attribute changes. Sending a paginated subset can remove unseen rows.

Use `links.related` for full records and `links.self` for identifiers. Include relationship names in [sparse fieldsets](Sorting-Pagination-and-Sparse-Fieldsets#select-attributes). Send bare JSON:API headers, remove unknown query parameters and handle the [stricter error responses](Content-Types-and-Errors).
