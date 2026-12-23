# Expose an existing table or view

Map the tables and columns you want clients to see. Start with read-only database credentials and GET routes. Use a stable, unique, non-null key for each record, including rows in a view.

Suppose an existing `customers` table has columns `customer_id`, `display_name` and additional private columns. This Flask application reads its connection URL from the environment and maps only the two public columns.

```python
import os
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
from safrs import SAFRSBase, SafrsApi

app = Flask(__name__)
app.config["SQLALCHEMY_DATABASE_URI"] = os.environ["DATABASE_URL"]
db = SQLAlchemy(app)


class Customer(SAFRSBase, db.Model):
    __tablename__ = "customers"
    id = db.Column("customer_id", db.Integer, primary_key=True)
    name = db.Column("display_name", db.String)
    http_methods = {"GET"}


with app.app_context():
    api = SafrsApi(app, app_db=db, prefix="/api")
    api.expose_object(Customer)
```

Set `DATABASE_URL` to the existing database and install the SQLAlchemy driver it uses. Start the app as in the [Flask quickstart](API-Creation). Request `GET /api/customers/`. Expect `type` equal to `Customer` and the mapped attribute `name`. The example runs no schema creation or migration.

For [FastAPI](Quickstart-FastAPI), use SQLAlchemy's `Column`, `Integer` and `String` with your declarative base and session factory. Skip `Base.metadata.create_all(engine)` when the schema is already managed elsewhere.

## Use multiple databases in Flask

Set `app.config["SQLALCHEMY_BINDS"] = {"crm": os.environ["CRM_URL"]}` before creating `db`. Put `__bind_key__ = "crm"` on `Customer` and other models stored there. Keep each relationship and its foreign keys on the same bind. Pass the configured `db` to `SafrsApi` and expose each model as usual.

Before enabling writes, check column nullability, required unmapped columns, generated IDs and database constraints. Map [relationships](Relationships-and-Includes) deliberately and apply [access rules](Access-Control) to each target.
