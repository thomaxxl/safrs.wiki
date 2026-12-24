# Send JSON:API requests and handle errors

Use `Accept: application/vnd.api+json` to request a JSON:API response. On writes also send `Content-Type: application/vnd.api+json`. Use the bare media type unless the endpoint documents an extension. Some routes accept `application/json`, including [raw RPCs](RPC). See [client compatibility](Compatibility) for negotiation limits.

FastAPI uses `safrs.fastapi.JSONAPIResponse` for JSON:API responses. You can also use this response class on a custom FastAPI route that already builds its own document.

Check the HTTP status first. Skip body parsing for `204`. On failure, look for a top-level `errors` array. A typical error looks like this.

```json
{"errors":[{"status":"400","detail":"Invalid datetime value"}]}
```

Treat the detail as a message for people. Use the HTTP status for program logic. Framework or proxy failures can have other response shapes.

| Status | What to check |
| --- | --- |
| `400` | Invalid value, ID, query filter, RPC arguments or [request shape](Input-Validation) |
| `401` / `403` | Authentication, denied operation or representation, a legacy resource PATCH changing linkage, or a strict POST with disabled client IDs |
| `404` | Route, resource or referenced target missing. A protected row can also be hidden |
| `405` | Method disabled or used on the wrong route |
| `406` | Strict mode rejected an invalid JSON:API `Accept` choice. Retry with the bare media type |
| `409` | Conflicting insert, constraint failure, relationship conflict, or a conflicting type or PATCH ID in strict mode |
| `413` | Request exceeds the configured body limit |
| `415` | Unsupported request media type. In strict mode check for a charset or unsupported extension on JSON:API `Content-Type` |
| `422` | FastAPI request validation or a configured application error |
| `500` | Unexpected server error. Check [logs](Debug-Logs) |

For a rejected write, fetch the affected resource before retrying. Avoid blindly repeating POST when you cannot tell whether a request committed. See [transaction handling](Transactions-and-Sessions) and [troubleshooting](Troubleshooting).
