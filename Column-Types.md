
Using SQLAlchemy `TypeDecorator` subclasses it is possible to create custom columns, for example:

```
    email = db.Column(EmailType)
```

```python
class EmailType(TypeDecorator):
    """
        example class to perform email validation
        DB Email Type class: validates email address when bound
    """

    impl = db.String(767)

    def __init__(self, *args, **kwargs):
        super(*args, **kwargs)

    def process_bind_param(self, value, dialect):
        if "@" not in value:
            raise ValidationError("Email Validation Error {}".format(value))

        return value
```
&rarr; [Example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex02_column_type.py)

See also: https://docs.sqlalchemy.org/en/13/core/custom_types.html