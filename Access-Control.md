# Overview
The complexity of implementing proper API access control depends on the granularity of required the access control:

# Application-Wide Access Control
With application-level access control, all authenticated users can retrieve all API data. You can implement application-wide access control using the [flask `before_request` decorator](https://flask.palletsprojects.com/en/1.1.x/api/#flask.Flask.before_request).

# Class-Level Access Control
Access control can be enforced on the API endpoints by means of function decorators that will be applied to the API endpoints of the class where the decorators are declared. This is demonstrated in [this example](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_auth.py). In this example we add the [flask-httpauth](https://flask-httpauth.readthedocs.io/en/latest/) `login_required` decorator to the `decorators` list of the `User` class:

```python
class User(SAFRSBase, db.Model):
    """
        description: Protected user resource
    """

    __tablename__ = "users"
    id = db.Column(db.String(32), primary_key=True)
    username = db.Column(db.String(32))
    # The custom_decorators will be applied to all API endpoints
    decorators = [auth.login_required]
```

We create a simplistic `verify_password` function to verify the username and password sent in the Authorization header

```python
@auth.verify_password
def verify_password(username_or_token, password):
    # Implement your authentication here
    if username_or_token == "user" and password == "pass":
        return True

    return False
```

The decorators can be customized, [this example](https://github.com/thomaxxl/safrs/blob/master/examples/authentication/demo_post_auth.py) shows a custom decorator where authentication is only required for specific HTTP methods. These decorators are also applied to the relationships exposed by the class objects.

# Access Control for Attributes and Relationships
More granular access control for attributes can be implemented
- by overriding the `_s_check_perms` method
- by overriding the `_s_post` and `_s_patch` methods ([HTTP methods](HTTP-Methods))
- in the class `__init__` constructror for post requests
- in the `orm.reconstructor` for patch requests
- in the `to_dict` json serialization method
- using a [custom SQLAlchemy column type](Column-Types)

Access control for relationships can be implemented 
- in the relationship target classes.
- by overriding `_s_relationships`
- by overriding `_s_get_related`

# HTTP Method Decorators
Security controls can also be implemented by declaring decorators that will be executed when HTTP endpoints will be called.
This is explained [here](HTTP-Method-Decorators)