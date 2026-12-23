# Choose an example

Start with the [Flask](API-Creation) or [FastAPI](Quickstart-FastAPI) quickstart for matching models and [requests](API-Functionality). For a larger example, use the [source checkout](Installation#run-the-repository-examples) and choose a file below.

| Task | Example | Guide |
| --- | --- | --- |
| Expose one model | [Flask](https://github.com/thomaxxl/safrs/blob/master/examples/mini_app.py) or [FastAPI](https://github.com/thomaxxl/safrs/blob/master/examples/mini_fastapi_app.py) | [Model settings](SAFRSBase) |
| Connect users and books | [Relationship mapping](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex04_relationship.py) | [Includes and linkage](Relationships-and-Includes) |
| Add a computed field | [Attribute example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex03_jsonapi_attr.py) | [Computed inputs and outputs](JSON-encoding-and-decoding) |
| Add a search action | [Search helper](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex11_search.py) | [Filter syntax and custom hooks](JsonApi-filtering) |
| Expose custom actions | [RPC inputs and results](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py) | [RPC](RPC) |
| Expose a service without a table | [JABase example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex10_jabase.py) | [Service endpoints](Instances-without-a-SQLAlchemy-model) |
| Grant access to one row and field | [SQL grants](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex17_authorization_registry.py) | [Authorization registry](Authorization-Registry) |
| Customize Flask documentation | [Swagger metadata](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex12_swagger.py) | [Schema customization](Custom-Documentation) |
| Try an admin client with sample data | [Northwind with FastAPI](https://github.com/thomaxxl/safrs/tree/master/examples/docker_fastapi_demo) | [Docker demo](Docker) |

Example URLs and prefixes vary by app. Check the generated documentation for that example before reusing a request. Supply your own [authentication](Access-Control) before exposing any sample outside a local environment.
