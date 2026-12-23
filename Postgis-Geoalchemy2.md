# Serve PostGIS points as GeoJSON

Use PostgreSQL with PostGIS enabled, a PostgreSQL driver, GeoAlchemy2 and Shapely. This Flask model assumes an existing `places` table with a `geom` point column in SRID 4326.

```python
from geoalchemy2 import Geometry
from geoalchemy2.shape import to_shape
from shapely.geometry import mapping
from safrs import SAFRSBase, jsonapi_attr


class Place(SAFRSBase, db.Model):
    __tablename__ = "places"
    id = db.Column(db.Integer, primary_key=True)
    _geom = db.Column("geom", Geometry("POINT", srid=4326))
    http_methods = {"GET"}

    @jsonapi_attr(swagger_type="object", description="GeoJSON point")
    def geometry(self):
        if self._geom is None:
            return None
        return mapping(to_shape(self._geom))
```

Expose `Place` as in [existing databases](Exposing-Existing-Databases). The leading underscore hides the mapped geometry. The [computed attribute](JSON-encoding-and-decoding) returns a JSON-compatible geometry in `data.attributes.geometry`, for example `{"type":"Point","coordinates":[4.35,50.85]}`.

Coordinates here are longitude, then latitude. Convert other coordinate systems to the intended SRID before serialization. For write support, validate geometry type, coordinate ranges and SRID in a setter, convert to a GeoAlchemy2 value, then enable the appropriate [HTTP methods](HTTP-Methods).
