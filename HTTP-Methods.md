# Allowed HTTP Methods
You can limit the http methods that are allowd by declaring the `http_methods` class attribute:

```python
class Person(BaseModel):
    http_methods = ["get"]
```

# Method Customization
It is possible to customize the PATCH and POST methods of an instance by overriding the `SAFRSBase` `_s_patch` and `_s_post` methods. For example:

```python
    def _s_patch(self, *args, **kwargs):
        """
            Verify access when updating a user
        """
        print(kwargs)
        if g.user is self or g.user.role == "admin":
            return SAFRSBase._s_patch(self, *args, **kwargs)
        raise AuthorizationError("Not allowed")
```

The `kwargs` dictionary will contain the jsonapi `data.attributes`.