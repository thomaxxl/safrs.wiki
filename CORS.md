# Allow a browser client on another origin

A frontend at `http://localhost:5173` needs permission to call a SAFRS API on another port or host. Configure CORS in one place, either the application or its proxy. Replace the example origin with the frontend's exact scheme, host and port.

## Flask

Add Flask-Cors after creating the Flask app in the [quickstart](API-Creation).

```python
from flask_cors import CORS

CORS(
    app,
    resources={r"/api/.*": {"origins": ["http://localhost:5173"]}},
    allow_headers=["Content-Type", "Authorization"],
    expose_headers=["Location"],
)
```

## FastAPI

Install the middleware on the [FastAPI app](Quickstart-FastAPI) before serving requests.

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Content-Type", "Authorization"],
    expose_headers=["Location"],
)
```

## Check the preflight

```bash
curl -i -X OPTIONS "$API/Users/1/" \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: PATCH' \
  -H 'Access-Control-Request-Headers: content-type,authorization'
```

Check that the response permits the origin, method and headers. If you use cookies, configure credentials on both client and server and keep the allowed origins explicit. Apply [authentication and permissions](Access-Control) to the actual requests.
