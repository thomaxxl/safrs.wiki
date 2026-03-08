# Quickstart (Flask)

- Applies to: Flask
- Best example: [`examples/mini_app.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_app.py)
- Related pages: [Installation](Installation), [Quickstart (FastAPI)](Quickstart-FastAPI), [Relationships and Includes](Relationships-and-Includes)

## What this page covers

This page shows the smallest Flask + SQLAlchemy + SAFRS app that exposes one model as a JSON:API resource.

## Minimal model

The classic SAFRS pattern is:

1. create a Flask app,
2. initialize `SQLAlchemy`,
3. define models that inherit both `SAFRSBase` and the SQLAlchemy model base,
4. create a `SafrsApi`,
5. call `api.expose_object(Model)`.

Example based on [`examples/mini_app.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_app.py):

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from safrs import SAFRSBase, SafrsApi

db = SQLAlchemy()


class User(SAFRSBase, db.Model):
    __tablename__ = "Users"
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String)
    email = db.Column(db.String)


def create_app(host="127.0.0.1"):
    app = Flask("demo_app")
    app.config.update(SQLALCHEMY_DATABASE_URI="sqlite:///")
    db.init_app(app)
    with app.app_context():
        db.create_all()
        api = SafrsApi(app, host=host, port=5000, prefix="")
        api.expose_object(User)
        User(name="test", email="email@x.org")
    return app
```

## What `api.expose_object(User)` does

Exposing a model creates the resource URLs and documentation for that model. At a minimum this includes:

- a collection endpoint for `Users`
- an instance endpoint for `Users/{id}`
- generated documentation for the resource and its methods

## Run the app

```bash
python examples/mini_app.py
```

## Open the generated API

The example prints the API base URL on startup. SAFRS Flask also generates Swagger/OpenAPI documentation for the exposed resources.

If you want a slightly richer example that includes relationships, open:

- [`examples/demo_relationship.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_relationship.py)

## Important notes

- Models should inherit both `SAFRSBase` and the SQLAlchemy model base.
- Underscore-prefixed attributes are not part of the normal public JSON:API surface.
- `db_commit` and hook customization exist, but they are advanced topics. See [HTTP Methods and Hooks](HTTP-Methods) and [Customization](Customization).

## Next steps

- [Relationships and Includes](Relationships-and-Includes)
- [Filtering](JsonApi-filtering)
- [Customization](Customization)
