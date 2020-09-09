It is possible to create custom filter methods that will be called with the `filter=` url query parameter argument as function arguments, for example:

```python
class User(SAFRSBase, db.Model):

    id = db.Column(String, primary_key=True)
    username = db.Column(db.String(32))

    @classmethod
    def _s_filter(cls, *args, **kwargs):
        print(args, kwargs) # args[0] should contain the filter= url query parameter value
        return cls.query.filter_by(username = args[0])
```

The query results that are returned will be serialized as json:api objects.

