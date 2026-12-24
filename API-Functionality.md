# Read and write resources

Both quickstarts expose `class User` with `__tablename__ = "Users"`. The collection URL uses the table name. The JSON:API `type` defaults to the class name. Treat each `id` as an opaque string, including numeric and composite keys.

Set `API` as shown in the [Flask](API-Creation) or [FastAPI](Quickstart-FastAPI) quickstart. The examples below use a fresh database with one user.

## Create and fetch a user

```bash
curl -i "$API/Users/" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"User","attributes":{"name":"Lin"}}}'
```

A new row normally returns `201`. Use the returned `data.id` or `Location` header. The following requests assume the new ID is `"2"`.

```bash
curl -sS "$API/Users/2/"
curl -sS -G "$API/Users/" --data-urlencode 'filter[name]=Lin' --data-urlencode 'sort=id'
```

A single GET returns an object under `data`. A collection GET returns an array. Follow `links.next` when present. See [filtering](JsonApi-filtering) and [pagination](Sorting-Pagination-and-Sparse-Fieldsets).

## Change a field or delete the user

```bash
curl -i -X PATCH "$API/Users/2/" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"User","id":"2","attributes":{"name":"Lin Chen"}}}'
curl -i -X DELETE "$API/Users/2/"
```

Send the matching type and ID, and include only attributes you want to change. Omit `relationships` for attribute-only edits. Use the [relationship endpoint](Relationships-and-Includes#change-a-relationship) to change linkage. In strict mode you can [update attributes and relationships together](Relationships-and-Includes#resource-patch-and-relationship-patch).

## Choose the endpoint

| Task | Method and path |
| --- | --- |
| List or create | `GET` or `POST /Users/` |
| Read, update or delete one row | `GET`, `PATCH` or `DELETE /Users/{id}/` |
| Browse books belonging to the user | `GET /Users/{id}/books` |
| Fetch the user and books together | `GET /Users/{id}/?include=books` |
| Submit several new users | [`POST /Users/` with an array](Bulk-Requests) |

The last two book examples require a mapped `books` relationship. Actual routes depend on [allowed methods](HTTP-Methods) and [access control](Access-Control). For applications using client-generated IDs, check [POST upsert behavior](HTTP-Methods#client-generated-ids-and-upserts) before retrying a create.
