# Build compatible clients

Use these conventions when sharing a client between Flask and the experimental FastAPI adapter.

| Area | Client behavior |
| --- | --- |
| Media types | Send the bare JSON:API media type. Unsupported extensions or parameters may be accepted without being implemented. Do not rely on `406` or `415` to detect support |
| Query parameters | Send known parameter names only. Unknown parameters can be ignored. An unknown sort can return `400` on Flask and be ignored on FastAPI |
| Validation | Handle both `400` and `422` for malformed requests. A type or ID mismatch can return `400` or `403` instead of `409` |
| Creates | Omit IDs unless the model enables client IDs. A supplied ID may be ignored. Use the returned `data.id` and follow the resource link. FastAPI's `Location` can differ from `links.self` by a trailing slash |
| Links and includes | Without `include`, inline linkage can be `null` or `[]` even for populated relationships. A relationship GET can return full resources and an unassigned to-one can return `404` |
| Related pages | Follow `links.next`. Flask can report the current page length in both [count fields](Sorting-Pagination-and-Sparse-Fieldsets#interpret-counts) on ordinary list relationships |
| Sparse fields | Request explicit attributes. An empty fieldset can be treated as unrestricted, and relationship members may still appear |
| Nested creation | A POST containing a missing relationship target can still succeed. Use an existing target and verify the resulting association |
| Updates | Send matching `type` and `id`. Use a [relationship URL](Relationships-and-Includes) to change links. Resource PATCH rejects changed or missing linkage before applying attributes |

Check your adapter's generated [schema](Custom-Documentation) and validate the response shape for the operations you use. See [error handling](Content-Types-and-Errors) and the [upgrade guide](Upgrading-to-3-3).
