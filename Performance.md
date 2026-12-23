# Load related records efficiently

## Choose the request shape

To browse one user's books, page the relationship. To show several users with a preview of their books, limit the included collection per user.

```http
GET /api/Users/1/books?sort=id&page[offset]=5&page[limit]=5
GET /api/Users/?sort=id&page[limit]=25&include=books&page[books][limit]=5
```

The second request returns at most 25 users and five books per user. An ordinary SQLAlchemy collection can still load all matching books before serialization. Use a dedicated [relationship URL](Relationships-and-Includes) when only one collection needs paging. Use [sparse fieldsets](Sorting-Pagination-and-Sparse-Fieldsets) to reduce response size. These do not guarantee that the database skips the omitted columns.

## Choose a relationship loader

Keep `OPTIMIZED_LOADING=True` for the include planner. Set `RELATIONSHIP_LOAD_STRATEGY` before configuring the API.

| Strategy | When to try it | Tradeoff |
| --- | --- | --- |
| `"joined"` (default) | To-one relations or small collections | Fewer round trips, but joining several collections can multiply rows |
| `"selectin"` | Multiple collections | Separate queries avoid large join results |
| `"auto"` | Mixed to-one and to-many paths | Joins scalar relationships and uses select-in loading for eligible collections |

For Flask, set `app.config["RELATIONSHIP_LOAD_STRATEGY"] = "auto"`. For standalone FastAPI, set `safrs.SAFRS.RELATIONSHIP_LOAD_STRATEGY = "auto"`. Clients cannot select the loader through a query parameter.

The planner respects special loader modes. Composite keys can require a joined fallback when the database cannot handle tuple membership.

## Dynamic collections

For existing `lazy="dynamic"` one-to-many mappings, `DYNAMIC_INCLUDE_BATCHING=True` lets SAFRS fetch eligible pages for multiple parents together. This requires a compatible join and database window functions. Complex joins, custom scopes or access checks can require per-parent reads. Set the switch to `False` to compare the two paths with your data.

On Flask with SQLite, combining `lazy="dynamic"` with a relationship-level `order_by` can cause a relationship GET to return `400` even when the include succeeds. Keep the [quickstart mapping](Relationships-and-Includes#add-books-to-the-quickstart) for an ordered list. If you need a dynamic collection, omit the mapping's `order_by` and request `GET /api/Users/1/books?sort=title,id` for a stable order on that route.

## Diagnose an expensive request

- Compare the same filters, page, order and caller with and without each include. Inspect SQL statements, loaded ORM objects and response bytes.
- Look for computed getters that execute a query for every returned row. Avoid loading entire collections to calculate a single summary.
- Apply row visibility in [the database query](Access-Control) before counting. Inspect the count and sorted page queries separately when choosing indexes.
- Check empty and large collections. Verify the same IDs, order, totals, links and permissions after changing loaders.
