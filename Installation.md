# Install SAFRS

Use Python 3.10 or later. Create an isolated environment on macOS or Linux.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Choose an adapter

| Application | Install | Verify |
| --- | --- | --- |
| [Flask](API-Creation) | `python -m pip install safrs` | `python -c "from safrs import SafrsApi"` |
| [FastAPI](Quickstart-FastAPI) or both | `python -m pip install "safrs[fastapi]"` | `python -c "from safrs.fastapi import SafrsFastAPI"` |

SAFRS 3.3 includes Flask and Flask-SQLAlchemy by default. The `fastapi` extra adds `fastapi[standard]`, including the Uvicorn server. You can add it to an existing Flask environment with the second command. Quote the brackets in a shell. In a requirements file, write `safrs[fastapi]` without quotes and keep any version constraint after the bracket.

Both quickstarts use SQLite. For another database, install its SQLAlchemy driver. Check the installed version with `python -c "import safrs; print(safrs.__version__)"`. For 3.2 applications, see [Upgrading to 3.3](Upgrading-to-3-3).

## Run the repository examples

The `examples/` directory comes with the source checkout. In an activated environment, run the following commands to use that checkout.

```bash
git clone https://github.com/thomaxxl/safrs
cd safrs
python -m pip install -e .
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

The `flask` extra remains available for compatibility. The `all`, `dev` and `test` extras include both adapters. A previous FastAPI installation can remain in an upgraded environment. To verify the default dependencies, start in a fresh virtual environment and run `python -m pip check` after installation.

This snippet prints the available extras and dependency ranges.

```python
from importlib.metadata import metadata

package = metadata("safrs")
print(package.get_all("Provides-Extra"))
print(*package.get_all("Requires-Dist"), sep="\n")
```
