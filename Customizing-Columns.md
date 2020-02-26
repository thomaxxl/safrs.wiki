# API Customization

Example implementation in https://github.com/thomaxxl/safrs/blob/master/examples/demo_pythonanywhere_com.py

## Don't serialize columns
# Some customized columns
```python
class HiddenColumn(db.Column):
    """
        The "expose" attribute indicates that the column shouldn't be exposed
    """
    expose = False
```

```python
class Person(BaseModel):

    __tablename__ = "People"
    id = db.Column(db.String, primary_key=True)
    name = db.Column(db.String, default="")
    password = HiddenColumn(db.String, default="")
```

# Swagger Customization
```python
class DocumentedColumn(db.Column):
    """
        The class attributes are used for the swagger
    """
    description = "My custom column description"
    swagger_type = "string"
    swagger_format = "string"
    name_format = "filter[{}]" # Format string with the column name as argument
    required = False
```