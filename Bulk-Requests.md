# Create multiple resources

Both adapters accept a JSON:API document with an array in `data` on a collection POST. For the [quickstart model](API-Functionality), send the following request.

```bash
curl -i "$API/Users/" \
  -H 'Content-Type: application/vnd.api+json; ext=bulk' \
  -d '{"data":[{"type":"User","attributes":{"name":"Ada"}},{"type":"User","attributes":{"name":"Lin"}}]}'
```

Flask also accepts the array without `ext=bulk` and logs a warning. Use the same resource type for each item.

## Handle the response

- All new rows return `201`. If any row updates an existing ID through [upsert](HTTP-Methods#client-generated-ids-and-upserts), expect `200`.
- For multiple rows, `data` is an array. For a one-item array, Flask returns an array and FastAPI returns an object. Send a single object for one row to get a consistent shape.
- With SAFRS managing the [transaction](Transactions-and-Sessions), a rejected item or denied response rolls back the batch. A mixed batch can require both create and update permissions.

The default `MAX_BULK_ITEMS` is 1,000. The [body and resource limits](Configuration-Reference) also apply. Split larger batches into separate requests. Each request commits independently.

Generated collection routes support GET and POST. Use individual instance requests for PATCH and DELETE. A [relationship PATCH](Relationships-and-Includes#change-a-relationship) with an array replaces membership in one relationship.
