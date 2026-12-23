# Install SAFRS

Use Python 3.10 or later. These commands create an isolated environment on macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install safrs
python -c "import safrs; print(safrs.__version__)"
```

The 3.3 examples use APIs such as `session_factory` and `jsonapi_filter_fields`. Check the version printed above before using them. If you have 3.2, see [Upgrading to 3.3](Upgrading-to-3-3).

The standard package includes Flask, Flask-SQLAlchemy and FastAPI with its standard dependencies. You can start with either [Flask](API-Creation) or [FastAPI](Quickstart-FastAPI). Both quickstarts use SQLite. For a different database, install the driver required by your SQLAlchemy connection URL.

## Run the repository examples

The `examples/` directory comes with the source checkout. In an activated environment, run the following commands to use that checkout.

```bash
git clone https://github.com/thomaxxl/safrs
cd safrs
python -m pip install -e .
python examples/mini_app.py
```

For the larger [examples](Examples), install their additional requirements as needed.

```bash
python -m pip install -r examples/requirements.txt
```

## Check dependencies

The `flask` and `fastapi` extras overlap with the default installation. The package also lists `all`, `dev` and `test`. If an older installation recipe uses `admin` or `db2api`, check whether your distribution actually provides that extra. This snippet prints the available extras and dependency ranges.

```python
from importlib.metadata import metadata

package = metadata("safrs")
print(package.get_all("Provides-Extra"))
print(*package.get_all("Requires-Dist"), sep="\n")
```
