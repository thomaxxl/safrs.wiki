# Stateless Endpoints / JABase

- Applies to: Flask-first examples; concepts also matter for broader SAFRS usage
- Best examples: [`examples/demo_stateless.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_stateless.py), [`examples/mini_examples/ex09_stateless.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex09_stateless.py), [`examples/mini_examples/ex10_jabase.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex10_jabase.py)
- Related pages: [RPC](RPC), [Examples](Examples)

## When to use this

Use these patterns when you want a SAFRS-style endpoint without a normal SQLAlchemy model behind it.

## Two common paths

- stateless SAFRSBase-style objects
- `JABase`

## `JABase`

`JABase` is useful for service-style endpoints and RPC-heavy use cases.

Example:

- [`examples/mini_examples/ex10_jabase.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex10_jabase.py)

## Caveat

These patterns are more advanced than the standard SQLAlchemy model workflow. Use the regular SAFRSBase + SQLAlchemy path unless you specifically need stateless behavior.
