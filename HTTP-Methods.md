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

An `_s_post` override should be a classmethod (`POST` is used to create an instance so an instance does not yet exist when this method is called)

```python
    @classmethod
    def _s_post(cls, *args, **kwargs):
        print(kwargs)
        result = User(*args, **kwargs)
        print(result)
        return result
```

[Example](https://gist.github.com/thomaxxl/48fbd9c0401e677a588c8048522310bd)