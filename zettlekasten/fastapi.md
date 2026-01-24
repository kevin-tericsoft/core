
What is a framework?
- frameworks just take the programming language and enforce some opinions on it. 
- in a more formal way, it is a structured runtime environment plus conventions
- It defines **the control flow**, while you fill in **the domain logic**.

The defining trait: **Inversion of control (IoC)**.  
In a library, _you_ call the code.  
In a framework, _the framework calls your code_.


FASTAPI = Python + ASGI server + async event loop


Uvicorn is an **ASGI server**.  
Starlette is an **ASGI framework**.


asynchronous I/O
Explicit async/sync separation (`async def` vs `def`). **ASGI async model** → high concurrency without thread explosion.
type safety
dependency injection - clean service boundaries and testing.
OpenAPI generation for every endpoint.
Starlette middleware architecture.
ASGI-native
Stateless by default (ideal for autoscaling, hence very suitable for microservices
**Container-native** → simple to Dockerize and deploy via Kubernetes or ECS.

as the name says, this is mostly for API-heavy projects and you want to get started fast.


so fastapi is just like express + typescript? but you also have other small stuff sprinkled on it. 


fast api is good for microservices, APIs, BFF-layers

You want **auto-documented**, type-safe endpoints? how?

|Layer|Flask|Django|FastAPI|
|---|---|---|---|
|Architecture|WSGI|WSGI (partial ASGI)|ASGI-native|
|Concurrency|Threaded|Threaded|Async|
|Type System|Dynamic|Dynamic|Typed|
|Request handling|Manual|Built-in|Declarative|
|Validation|Manual or Marshmallow|Forms/Serializers|Pydantic models|
|Docs|Manual|Manual|Auto (Swagger/OpenAPI)|
|Performance|Medium|Low|High|
|Ideal use|Simple API or prototype|Large monolith|Modern async APIs|

### Best practices

- **Structure**: `routers/`, `schemas/`, `services/`, `models/`, `dependencies/`.
- **Initialize services per-request** if they maintain state; reuse global singletons only for stateless or thread-safe resources.
- **Use async DB drivers** (`asyncpg`, `encode/databases`).
- **Keep endpoints thin**—move logic to service classes.
- **Leverage dependency injection** for authentication, caching, logging.
- **Monitor with Prometheus / OpenTelemetry** integrated via middleware.



FastAPI fits as the **application layer** inside a modern backend system—stateless, horizontally scalable, API-focused. It sits between the **gateway** and the **infrastructure services**.



folder structure
	/app
	 ├── main.py               # entrypoint
	 ├── api/                  # routers
	 ├── services/             # business logic
	 ├── models/               # ORM or schema definitions
	 ├── schemas/              # Pydantic models
	 ├── dependencies/         # DI functions
	 ├── core/                 # config, middleware, security
	 └── infra/

**Clean Architecture / Hexagonal Architecture**
how is this architecture related to dependency injection?


http/rest for accepting incoming traffic, then the async handlers take care of the bussiness logic and stuff, database is probably sql with an orm, cache is key-value, queues are pub-sub, and observability is done through middlewares



why is fastapi a cloud-native fit?


dependabot
pytest


the async nature of fastapi means that it is able to take care of multiple requests at the same time. 

async means non-blocking. so when the result is awaited, the event loop can take care of other tasks. 

so coroutines run somewhere else 
and normal functions run somewhere else

uvicorn starts a main thread, coroutines run in the main event loop. 


multi threading in python is not parallel.
sync router is Concurrency not Parallelism. In python parallelism is achieved only by multiprocessing