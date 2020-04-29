You can limit the http methods that are allowd by declaring the `http_methods` class attribute:

```python
class Person(BaseModel):
    http_methods = ["get"]
```