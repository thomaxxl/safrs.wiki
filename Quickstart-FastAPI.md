# Quickstart with FastAPI

The experimental FastAPI adapter exposes SQLAlchemy models using FastAPI routes and OpenAPI. Install the [FastAPI extra](Installation#choose-an-adapter) in the environment that will serve the app. For the 3.3.0 candidate, run `python -m pip install -e ".[fastapi]"` from the source checkout.

Save this as `fastapi_app.py`. The example creates `users.db` in the working directory.

```python
from types import SimpleNamespace

from fastapi import FastAPI
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, scoped_session, sessionmaker

from safrs import SAFRSBase
from safrs.fastapi import SafrsFastAPI


class Base(DeclarativeBase):
    pass


class User(SAFRSBase, Base):
    __tablename__ = "Users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]


engine = create_engine("sqlite:///users.db")
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
database = SimpleNamespace(Model=Base, session=scoped_session(Session))
with Session.begin() as session:
    if session.get(User, 1) is None:
        session.execute(User.__table__.insert().values(id=1, name="Ada"))

app = FastAPI()
api = SafrsFastAPI(app, prefix="/api", app_db=database, session_factory=Session)
api.expose_object(User)
```

Run the app from the directory containing the file.

```bash
python -m uvicorn fastapi_app:app --port 8000
```

Open [Swagger UI](http://127.0.0.1:8000/docs) or the [OpenAPI document](http://127.0.0.1:8000/openapi.json). SAFRS also serves `/swagger.json` as a compatibility alias. In a second terminal, run the following commands.

```bash
export API=http://127.0.0.1:8000/api
curl -sS "$API/Users/1/"
```

Expect a `User` resource with `id` equal to `"1"`. Continue with [CRUD requests](API-Functionality).

## Configure the adapter

- `session_factory=Session` gives each request a fresh synchronous SQLAlchemy session. Use [`current_session()`](Transactions-and-Sessions) in model methods, dependencies and RPCs. SAFRS handles cleanup by default.
- `app_db=database` binds the model base and fallback session to this API. With a factory alone, ordinary generated routes can use the factory without a wrapper. An explicit database is useful for scripts and multiple applications.
- Use [FastAPI dependencies and operation policies](FastAPI-Authorization) to protect data. Protect documentation separately with `docs_dependencies`. The sample is public.
- `relationship_item_mode` controls optional item GET routes. See [relationships](Relationships-and-Includes). The default [JSON:API mode](Compatibility) is `legacy`. Set `jsonapi_mode="strict"` on the adapter to enable strict relationship links and request checks.
