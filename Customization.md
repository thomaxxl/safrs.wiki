# Choose a customization

| Task | Start with |
| --- | --- |
| Restrict routes or hide columns | [Model settings](SAFRSBase#model-settings) |
| Use an existing database or view | [Map selected columns](Exposing-Existing-Databases) |
| Add a computed field, input parser or setter | [`@jsonapi_attr`](JSON-encoding-and-decoding) |
| Store structured values | [Column types](Column-Types) and [PostGIS geometry](Postgis-Geoalchemy2) |
| Change how a client searches | [Custom filters](JsonApi-filtering#define-a-custom-filter) |
| Restrict visible rows and totals | [Query scopes](Access-Control#scope-rows-before-counting-them) or [SQL grants](Authorization-Registry) |
| Control who can call a route | [Flask decorators](HTTP-Method-Decorators) or [FastAPI policies](FastAPI-Authorization) |
| Validate or modify writes | [HTTP methods and hooks](HTTP-Methods) and [transactions](Transactions-and-Sessions) |
| Add a named operation | [RPCs](RPC) or [JABase services](Instances-without-a-SQLAlchemy-model) |
| Add response metadata or change the base collection | [Model hooks](SAFRSBase-Customization) |
| Change examples, paths or descriptions | [Generated documentation](Custom-Documentation) |
| Limit request size or adjust loading | [Configuration](Configuration-Reference) and [relationship loading](Performance) |

After changing a model, check the generated schema and try a read and a write as each supported caller. For relationships, also check access through [includes and relationship URLs](Relationships-and-Includes).
