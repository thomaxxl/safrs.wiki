# Expose a service with JABase

For a Flask service that has no mapped table, use `JABase` and a static [RPC](RPC). Add this class to the [Flask quickstart](API-Creation) before constructing the API.

```python
from safrs import JABase, ValidationError, jsonapi_rpc


class TextService(JABase):
    @staticmethod
    @jsonapi_rpc(http_methods=["POST"], valid_jsonapi=False)
    def clean(text):
        if not isinstance(text, str):
            raise ValidationError("Expected a string")
        return {"text": text.strip()}
```

Add `api.expose_object(TextService)` alongside the other registration inside the app context. This method accepts a plain JSON object.

```bash
curl -sS "$API/TextService/clean" \
  -H 'Content-Type: application/json' \
  -d '{"text":"  Ada  "}'
```

Expect `{"text":"Ada"}`. Your application handles input validation, permissions and any persistence. Use [SAFRSBase](SAFRSBase) with a mapped table when you need database-backed collections, filters and relationships.

See the [standalone JABase example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex10_jabase.py).
