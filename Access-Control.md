# Control access to resources

Authenticate each request in your application. Pass the verified identity to [Flask decorators](HTTP-Method-Decorators) or [FastAPI dependencies](FastAPI-Authorization). The quickstarts expose public APIs until you add these checks.

| Requirement | Where to configure it |
| --- | --- |
| Remove a route for everyone | [`http_methods`](HTTP-Methods) on the model and relationship |
| Restrict an operation to certain callers | Flask `method_decorators` or FastAPI operation dependencies |
| Hide other tenants' rows, including their contribution to totals | `_s_query_scope` or [SQL grants](Authorization-Registry) |
| Reject a returned object | `response_authorizer(model, instance, request)` |
| Restrict linked objects or cascades | `_s_check_instance_access(action)` on the target |
| Hide or restrict fields | `exclude_attrs`, `exclude_rels`, column `permissions`, `_s_check_perm` or field grants |
| Restrict documentation | `docs_decorators` or `docs_dependencies` on the adapter |

## Scope rows before counting them

Assume a model has a mapped `tenant_id`. Have your authentication code put the verified tenant in `current_session().info["tenant_id"]` on each request. Import `current_session` from `safrs` at module level and add these methods to the model.

```python
@classmethod
def _s_query_scope(cls, query_or_items):
    tenant = current_session().info["tenant_id"]
    if hasattr(query_or_items, "filter"):
        return query_or_items.filter(cls.tenant_id == tenant)
    return [row for row in query_or_items if row.tenant_id == tenant]

def _s_check_instance_access(self, action="read"):
    return self.tenant_id == current_session().info["tenant_id"]
```

The scope runs before sorting, counting and slicing collections, including related collections and includes. Return a query whenever possible. A per-object policy alone can require scanning up to `MAX_AUTHORIZATION_SCAN` rows. A denied object can reject the entire document.

The instance hook receives `read`, `link`, `unlink` or `cascade_delete`. Return `False` to deny. The sample checks tenant membership for each action. **Authorize writes separately**, including direct ID updates, upserts and deletes. Derive ownership from the verified identity and prevent clients from changing it.

## Limit fields

Set `exclude_attrs = ["internal_note"]` on a model to hide a mapped attribute. Set `Model.created_at.property.columns[0].permissions = "r"` before exposure for a read-only column. Hide a relationship and its foreign key separately.

For dynamic access, `_s_check_perm(property_name, permission)` receives `"r"` or `"w"`. Support checks on both the class and individual instances and preserve SAFRS's default exclusions. Avoid caching a caller's permissions across requests. Check any custom serializers and raw [RPC results](RPC) for values copied from restricted fields.

Verify a denied caller against single IDs, filtered totals, related records, includes and write responses. A successful write that returns a resource also requires permission to read that resource. See [transactions](Transactions-and-Sessions) for rollback behavior.
