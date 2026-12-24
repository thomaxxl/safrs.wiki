# Install SAFRS

Use Python 3.10 or later. Create an isolated environment on macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Choose an adapter

This guide covers the 3.3.0 candidate. **While PyPI still serves 3.2.0, use the checkout column** from the root of your 3.3.0 source checkout, next to `pyproject.toml`. Installing an unversioned package from PyPI can give you an older API.

| Application | From this checkout | Once 3.3.0 is on PyPI |
| --- | --- | --- |
| [Flask](API-Creation) | `python -m pip install -e .` | `python -m pip install "safrs==3.3.0"` |
| [FastAPI](Quickstart-FastAPI) or both | `python -m pip install -e ".[fastapi]"` | `python -m pip install "safrs[fastapi]==3.3.0"` |

SAFRS 3.3 includes Flask and Flask-SQLAlchemy by default. The `fastapi` extra adds `fastapi[standard]`, including the Uvicorn server. You can add it to an existing Flask environment. Quote the brackets in a shell. In a requirements file, write `safrs[fastapi]` without quotes and keep any version constraint after the bracket.

Verify the version and imported source path from your application directory. For an editable installation the path should point into your checkout.

```bash
python -c "import safrs; from safrs import SafrsApi; print(safrs.__version__, safrs.__file__)"
python -m pip check
```

For FastAPI also run `python -c "from safrs.fastapi import SafrsFastAPI"`. Both quickstarts use SQLite. For another database, install its SQLAlchemy driver. For 3.2 applications, see [Upgrading to 3.3](Upgrading-to-3-3).

## Run the repository examples

The [source repository](https://github.com/thomaxxl/safrs) includes the `examples/` directory. From the same checkout and activated environment used above, run the Flask example.

```bash
python examples/mini_app.py
```

For the FastAPI example, run these commands from the same checkout.

```bash
python -m pip install -e ".[fastapi]"
python examples/mini_fastapi_app.py
```

For the larger [examples](Examples), install their additional requirements as needed.

```bash
python -m pip install -r examples/requirements.txt
```

## Check dependencies

The `flask` extra remains available for compatibility. A previous FastAPI installation can remain in an upgraded environment. Use a fresh virtual environment when checking which dependencies a plain install brings in.

This snippet prints the available extras and dependency ranges.

```python
from importlib.metadata import metadata

package = metadata("safrs")
print(package.get_all("Provides-Extra"))
print(*package.get_all("Requires-Dist"), sep="\n")
```
