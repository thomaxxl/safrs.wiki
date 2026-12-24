# Quickstart with Flask

After [installing SAFRS](Installation), save this as `flask_app.py`. It exposes a `User` model at `/api/Users/` and creates a sample row in an in-memory SQLite database. Restarting the process resets the example.

```python
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from safrs import SAFRSBase, SafrsApi

app = Flask(__name__)
app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite://"
db = SQLAlchemy(app)


class User(SAFRSBase, db.Model):
    __tablename__ = "Users"
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String, nullable=False)


with app.app_context():
    db.create_all()
    api = SafrsApi(app, app_db=db, prefix="/api", host="127.0.0.1", port=5000)
    api.expose_object(User)
    db.session.add(User(name="Ada"))
    db.session.commit()
```

Start the local server from the directory containing the file.

```bash
python -m flask --app flask_app run --port 5000
```

Open [Swagger UI](http://127.0.0.1:5000/api/) or the [Swagger document](http://127.0.0.1:5000/api/swagger.json). In a second terminal, set the API base URL and fetch the first user.

```bash
export API=http://127.0.0.1:5000/api
curl -sS "$API/Users/1/"
```

The collection path uses `Users` from `__tablename__`. The resource in `data` has `type` equal to `User` and a string `id` of `"1"`. Try [writing a record](API-Functionality) or [adding books to the model](Relationships-and-Includes).

## Use your own app

Initialize Flask-SQLAlchemy first. Register public models inside the app context and set [configuration](Configuration-Reference) before constructing `SafrsApi`. The default [JSON:API mode](Compatibility) is `legacy`. Set `jsonapi_mode="strict"` on the adapter to enable strict relationship links and request checks.

Flask also supports `api.expose(User, Book)` to register several models with the same options. Use separate calls for different access rules.

Use migrations for persistent tables. `create_all()` creates missing tables and leaves existing columns unchanged. See [existing databases and binds](Exposing-Existing-Databases) for an application with an established schema.

The sample routes and documentation are public. See [Flask access control](HTTP-Method-Decorators) to restrict them and [transactions](Transactions-and-Sessions) for request writes.
