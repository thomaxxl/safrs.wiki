# Run the FastAPI demo with Docker

Use the [Northwind demo](https://github.com/thomaxxl/safrs/tree/master/examples/docker_fastapi_demo) to try a React admin client and a SAFRS API on the same origin. Compose builds the image from the full repository and installs that checkout's SAFRS with the FastAPI extra. Keep the demo inside the checkout so the build can find the package. For your own models, start with the [FastAPI quickstart](Quickstart-FastAPI).

From the [source checkout](Installation#run-the-repository-examples), run Docker Compose.

```bash
cd examples/docker_fastapi_demo
docker compose up --build
```

By default the port is bound to the local machine. Open the [demo home](http://127.0.0.1:8000/), [admin app](http://127.0.0.1:8000/admin-app/) or [API docs](http://127.0.0.1:8000/docs). The home page also links to separate relationship, authentication, filtering, RPC and search examples.

To use another port, start with `DEMO_PORT=9090 docker compose up --build` and open `http://localhost:9090/`. To stop the demo, run `docker compose down` from the same directory. The named database volume persists across restarts.

Use this demo in a local environment. It serves example code and development tools. See the [Compose instructions](https://github.com/thomaxxl/safrs/blob/master/examples/docker_fastapi_demo/README.md) for running with local source files.
