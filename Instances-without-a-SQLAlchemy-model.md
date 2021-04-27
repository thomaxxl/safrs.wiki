It's possible to implement jsonapi endpoints for objects that have no SQLAlchemy model. SAFRS was originally designed to reflect database objects. To expose objects that are not tied to a database, you should override some jsonapi properties in the object definition.

### Example 1
[small example](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex09_stateless.py) without relationships

### Example 2
The [demo_stateless.py](https://github.com/thomaxxl/safrs/blob/master/examples/demo_stateless.py) example demonstrates how to create an exposed object that is not based on an SQLAlchemy instance.
