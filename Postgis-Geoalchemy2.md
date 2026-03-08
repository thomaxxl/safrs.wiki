# PostGIS / GeoAlchemy2

- Applies to: Flask first, conceptually portable to FastAPI
- Best example: [`examples/demo_geoalchemy.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_geoalchemy.py)
- Related pages: [Column Types](Column-Types), [JSON Encoding and Decoding](JSON-encoding-and-decoding), [Examples](Examples)

SAFRS can expose models that use GeoAlchemy2 / PostGIS columns, but this is still an advanced integration topic rather than a turnkey feature.

## What you need

- PostgreSQL with the `postgis` extension enabled
- GeoAlchemy2 in your application dependencies
- a model column such as `Geometry("POINT")`
- custom JSON encoding for geometry values if you want GeoJSON-style responses

## Core pattern

The working example in [`examples/demo_geoalchemy.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_geoalchemy.py) uses three moving parts:

- a SQLAlchemy model that stores the geometry column
- conversion logic that turns incoming JSON-like geometry into the database representation
- a custom JSON encoder that turns database geometry values back into API-safe JSON

In practice, SAFRS treats the field like any other SQLAlchemy-backed attribute. The extra work is in serialization and deserialization.

## Recommended approach

1. Build and test the SQLAlchemy / GeoAlchemy2 model first without SAFRS.
2. Decide on the API representation you want to expose, for example GeoJSON-like objects.
3. Add custom encoding and input parsing in the model layer.
4. Expose the model with SAFRS only after the database round-trip works.

## Caveats

- OpenAPI generation for geometry columns is only as good as the metadata you attach to the field.
- Clients should not assume all geospatial types are documented perfectly out of the box.
- Large geospatial queries and distance calculations can be expensive; test them independently from SAFRS.
- The example is Flask-based. If you use FastAPI, keep the model and encoding logic the same and adapt only the app bootstrap.

## Minimal checklist

- database extension enabled
- geometry column mapped correctly
- custom encoder returns JSON-safe data
- POST / PATCH input parsing converts client payload into the DB value
- example responses validated with a real client
