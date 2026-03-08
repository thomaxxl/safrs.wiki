# RPC / Custom Methods

- Applies to: Flask and FastAPI
- Best examples: [`examples/mini_examples/ex08_rpc.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py), [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)
- Related pages: [Customization](Customization), [HTTP Methods and Hooks](HTTP-Methods), [Examples](Examples)

## What this page covers

SAFRS supports JSON:API-style RPC endpoints through `@jsonapi_rpc`.

You can expose:

- class-level RPC methods
- instance-level RPC methods

## Class-level vs instance-level RPC

Class-level RPC methods live on the collection path, for example:

- `/Orders/add_order`

Instance-level RPC methods live on the instance path, for example:

- `/People/{id}/send_mail`

## Return shape

By default, RPC results are returned in JSON:API-compatible structures, often using `meta` when the result is not a normal resource payload.

For advanced cases, SAFRS also supports custom response helpers such as `SAFRSFormattedResponse`.

## Examples

- [`examples/mini_examples/ex08_rpc.py`](https://github.com/thomaxxl/safrs/blob/master/examples/mini_examples/ex08_rpc.py)
- [`examples/demo_pythonanywhere_com.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_pythonanywhere_com.py)
- [`examples/demo_fastapi.py`](https://github.com/thomaxxl/safrs/blob/master/examples/demo_fastapi.py)

## FastAPI note

The FastAPI adapter also discovers and documents `@jsonapi_rpc` methods. See the FastAPI demo for working examples.
