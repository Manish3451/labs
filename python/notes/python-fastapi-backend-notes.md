# Python & FastAPI Backend Engineering — Complete Study Notes

**Level:** Foundations → Intermediate Backend Engineering
**Goal:** Understand, review, debug, and explain production Python/FastAPI applications.

---

# 1. Python Fundamentals

## 1.1 Variables, Objects, and References

Python variables hold references to objects, not boxes containing the objects themselves.

```python
a = [1, 2, 3]
b = a

b.append(4)

print(a)  # [1, 2, 3, 4]
```

Both `a` and `b` refer to the same list.

### Mutable vs Immutable

| Mutable objects | Immutable objects |
|---|---|
| `list` | `int` |
| `dict` | `float` |
| `set` | `str` |
| Most custom objects | `tuple` (its contents may include mutable objects) |

A mutable object can be modified without creating a new object.

### Shallow Copy vs Deep Copy

```python
import copy

a = [[1, 2], [3, 4]]

shallow = copy.copy(a)
deep = copy.deepcopy(a)

a[0].append(99)

print(shallow)  # [[1, 2, 99], [3, 4]]
print(deep)     # [[1, 2], [3, 4]]
```

- **Shallow copy:** Creates a new outer container, but nested objects may still be shared.
- **Deep copy:** Recursively copies nested objects, subject to the behavior of those objects.

**Backend use case:** Avoid unexpectedly mutating shared configuration, cached responses, or request data.

## 1.2 Functions

Functions encapsulate reusable behavior.

```python
def calculate_price(
    price: float,
    quantity: int
) -> float:
    return price * quantity
```

Important concepts:

- Parameters and arguments
- Return values
- Default arguments
- Positional vs keyword arguments
- Scope: local, enclosing, global, built-in
- Type hints

### Mutable Default Argument Problem

```python
# Avoid this
def add_item(item, items=[]):
    items.append(item)
    return items
```

The same default list is reused across calls.

Prefer:

```python
def add_item(item, items=None):
    if items is None:
        items = []

    items.append(item)
    return items
```

## 1.3 Classes and Objects

A class groups data and associated behavior.

```python
class CustomerService:
    def __init__(self, repository):
        self.repository = repository

    def get_customer(self, customer_id):
        return self.repository.get(customer_id)
```

### Important Terms

| Term | Meaning |
|---|---|
| Class | Blueprint defining behavior and attributes |
| Object | Instance of a class |
| `self` | Reference to the instance |
| `__init__` | Initialization method |
| Instance attribute | Data belonging to a particular object |
| Method | Function defined on a class |
| Composition | Building functionality using other objects |

For backend applications, **composition is often more useful than deep inheritance hierarchies**.

Example: a customer service receives a repository instead of implementing database access itself.

## 1.4 Dataclasses vs Pydantic vs Classes

### Ordinary class

Used when an object needs custom behavior and state.

### Dataclass

Automatically generates common methods, such as `__init__` and `__repr__`.

```python
from dataclasses import dataclass

@dataclass
class Customer:
    id: int
    name: str
```

Useful for internal data-oriented objects.

### Pydantic model

Designed for parsing, validating, and serializing structured data.

```python
from pydantic import BaseModel, Field

class CustomerInput(BaseModel):
    name: str = Field(min_length=2)
    age: int = Field(ge=18)
```

Pydantic performs runtime validation.

**Remember:** Python type hints and TypeScript-style static checking are not the same as runtime validation.

## 1.5 Type Hints

```python
def get_customer(customer_id: int) -> dict:
    return {"id": customer_id}
```

Common annotations:

```python
name: str
age: int
price: float
active: bool

ids: list[int]
prices: dict[str, float]

customer_id: int | None
```

`int | None` means a value may be an integer or `None`.

Type hints improve readability, editor support, static analysis, and compatibility with tools such as Pydantic.

They do not automatically enforce types in ordinary Python functions.

## 1.6 Exception Handling

Exceptions represent failures or unexpected conditions.

```python
try:
    result = process_customer()
except ValueError as exc:
    print(f"Invalid data: {exc}")
finally:
    print("Cleanup")
```

Important keywords:

- `try`: Run code that may fail.
- `except`: Handle a particular failure.
- `raise`: Raise an exception.
- `finally`: Execute cleanup logic.

### Best Practices

Catch specific exceptions rather than suppressing every error.

Avoid:

```python
try:
    process()
except Exception:
    pass
```

This hides failures and makes debugging difficult.

Use application-specific exceptions for expected business failures, and let unexpected failures propagate to logging/error-handling infrastructure.

---

# 2. Python Execution Concepts

## 2.1 Iterators

An iterator produces values one at a time.

```python
numbers = iter([10, 20, 30])

print(next(numbers))  # 10
print(next(numbers))  # 20
```

An iterator implements the iteration protocol, including `__next__()`.

## 2.2 Generators

A generator produces values lazily.

```python
def generate_ids():
    for i in range(3):
        yield i
```

Unlike returning a complete list, a generator can produce values incrementally.

**Backend applications:**

- Streaming data
- Processing large datasets
- Dependency cleanup
- Reading records incrementally

## 2.3 Context Managers

Context managers manage resource setup and cleanup.

```python
with open("data.txt") as file:
    content = file.read()
```

When the block exits, the file is closed.

For asynchronous resources:

```python
async with httpx.AsyncClient() as client:
    response = await client.get(url)
```

An asynchronous context manager supports asynchronous setup and cleanup.

Typical backend resources include HTTP clients, database sessions, and transactions.

## 2.4 Decorators

Decorators wrap or modify callable behavior.

```python
def log_execution(func):
    def wrapper():
        print("Before")
        result = func()
        print("After")
        return result

    return wrapper
```

A decorator is applied using `@`.

FastAPI uses decorators to register endpoints:

```python
@app.get("/customers")
def get_customers():
    return []
```

Here, `@app.get(...)` registers the function as an HTTP route.

## 2.5 Modules and Imports

Python modules help separate responsibilities.

```python
from services.customer_service import CustomerService
```

A module is generally a Python file, while a package groups related modules.

In a backend project, use modules for routes, schemas, services, database operations, and configuration.

---

# 3. Async Programming — First Principles

## 3.1 Synchronous Execution

Consider an external API that takes two seconds.

```python
import requests

def get_customer():
    response = requests.get(
        "https://api.example.com/customer"
    )
    return response.json()
```

The calling thread waits for the network operation to complete.

This is blocking I/O.

## 3.2 Asynchronous Execution

```python
import httpx

async def get_customer():
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.example.com/customer"
        )
        return response.json()
```

When the operation reaches a suspension point at `await`, the coroutine can yield control while waiting.

The event loop can execute other ready tasks.

### Important Definitions

| Concept | Meaning |
|---|---|
| Coroutine function | Function declared using `async def` |
| Coroutine object | Awaitable object produced by calling an async function |
| Task | Schedules a coroutine on the event loop |
| Event loop | Coordinates asynchronous execution |
| `await` | Waits for an awaitable while allowing suspension |
| Concurrency | Multiple tasks progress over overlapping periods |
| Parallelism | Multiple operations execute simultaneously |

**Async does not automatically mean parallel processing.**

## 3.3 Sequential vs Concurrent

Sequential:

```python
a = await fetch_a()
b = await fetch_b()
```

The second operation starts after the first completes.

Concurrent:

```python
import asyncio

a, b = await asyncio.gather(
    fetch_a(),
    fetch_b()
)
```

Both operations can make progress concurrently.

For independent I/O operations, this can reduce total waiting time.

## 3.4 `asyncio.gather()` vs `TaskGroup`

`asyncio.gather()` is useful for waiting for several awaitables and collecting their results.

```python
results = await asyncio.gather(
    fetch_customer(),
    fetch_orders()
)
```

`TaskGroup` provides structured concurrency.

```python
async with asyncio.TaskGroup() as tg:
    customer_task = tg.create_task(fetch_customer())
    orders_task = tg.create_task(fetch_orders())
```

By default, if one task in a `TaskGroup` fails with an exception other than cancellation, the group cancels its remaining tasks and waits for them to finish before raising the failure.

This makes the lifetime and failure behavior of related tasks easier to reason about.

`gather()` has different failure and cancellation semantics, so they are not interchangeable.

## 3.5 Blocking Operations in Async Code

Avoid:

```python
async def endpoint():
    time.sleep(5)
```

This blocks the event-loop thread.

Use asynchronous waiting:

```python
async def endpoint():
    await asyncio.sleep(5)
```

For I/O, use async-compatible clients and drivers.

### `def` vs `async def` in FastAPI

- `async def`: Appropriate for asynchronous I/O.
- `def`: Appropriate for synchronous endpoint code; FastAPI runs synchronous path-operation functions in a thread pool.

CPU-heavy operations do not automatically become parallel simply by using `async def`.

---

# 4. HTTP and REST API Fundamentals

## 4.1 What Is HTTP?

HTTP is the application protocol used to exchange requests and responses between clients and servers.

A request can contain:

- Method
- URL/path and query parameters
- Headers
- Body

Example:

```http
POST /customers HTTP/1.1
Content-Type: application/json

{
  "name": "Alex"
}
```

A response includes a status code, headers, and possibly a body.

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 1,
  "name": "Alex"
}
```

## 4.2 HTTP Methods

| Method | Typical purpose |
|---|---|
| GET | Read resources |
| POST | Create or submit data |
| PUT | Replace a resource |
| PATCH | Partially update |
| DELETE | Delete a resource |

GET is expected to be safe, meaning it should not be used for state-changing business operations.

PUT and DELETE are defined as idempotent methods. POST is not inherently idempotent, although applications can implement idempotency keys.

## 4.3 HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthenticated/invalid authentication |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

FastAPI commonly returns `422` when request validation fails.

## 4.4 Path, Query, and Body Parameters

```python
@app.get("/customers/{customer_id}")
def get_customer(
    customer_id: int,
    include_orders: bool = False
):
    ...
```

- `customer_id`: Path parameter.
- `include_orders`: Query parameter.

For structured JSON bodies, use Pydantic models.

---

# 5. FastAPI Fundamentals

## 5.1 What Is FastAPI?

FastAPI is a Python framework for building HTTP APIs using type annotations.

Key features include:

- Request parsing and validation
- Routing
- Dependency injection
- Async support
- Response serialization
- Automatic OpenAPI documentation
- Exception handling
- Middleware integration

## 5.2 What Is Uvicorn?

Uvicorn is an ASGI server.

Simplified flow:

```text
HTTP Client
    ↓
Uvicorn
    ↓
ASGI application
    ↓
FastAPI
    ↓
Endpoint
```

Uvicorn manages network-facing server execution and communicates with FastAPI through the ASGI interface.

## 5.3 Creating Routes

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
def health():
    return {"status": "ok"}
```

The decorator registers a route.

When `GET /health` arrives, FastAPI calls the matching function.

## 5.4 Request Bodies with Pydantic

```python
from pydantic import BaseModel, Field

class CustomerCreate(BaseModel):
    name: str = Field(min_length=2)
    email: str
```

```python
@app.post("/customers", status_code=201)
def create_customer(data: CustomerCreate):
    return {"name": data.name}
```

FastAPI:

1. Receives the request.
2. Parses the JSON body.
3. Validates it against the Pydantic model.
4. Supplies the validated model to the function.
5. Serializes the response.

Invalid input produces a validation response before the endpoint logic executes.

## 5.5 Response Models

```python
class CustomerResponse(BaseModel):
    id: int
    name: str

@app.get(
    "/customers/{customer_id}",
    response_model=CustomerResponse
)
def get_customer(customer_id: int):
    return {"id": customer_id, "name": "Alex"}
```

A response model controls the expected response structure and helps prevent unwanted fields from being returned.

---

# 6. Dependency Injection

## 6.1 What Is Dependency Injection?

Dependency injection means supplying a function with a resource or object it needs rather than requiring the function to construct it directly.

Without dependency injection:

```python
@app.get("/customers")
def get_customers():
    service = CustomerService()
    return service.get_all()
```

With dependency injection:

```python
from typing import Annotated
from fastapi import Depends

def get_customer_service():
    return CustomerService()

@app.get("/customers")
def get_customers(
    service: Annotated[
        CustomerService,
        Depends(get_customer_service)
    ]
):
    return service.get_all()
```

FastAPI resolves the dependency and supplies the service.

## 6.2 Understanding `Annotated`

```python
service: Annotated[
    CustomerService,
    Depends(get_customer_service)
]
```

Two pieces:

**`CustomerService`**

The annotated type of the parameter.

**`Depends(get_customer_service)`**

Metadata telling FastAPI how to obtain the dependency.

`Depends` receives a callable, not the result of manually invoking that callable.

## 6.3 Why Dependencies Matter

Common use cases include:

- Database sessions
- Services and repositories
- Authentication
- Authorization
- Shared configuration
- Request-scoped resources
- Testing with fake dependencies

## 6.4 Dependency Chains

A service may itself depend on a repository, which depends on a database session.

```text
Endpoint
   ↓
CustomerService
   ↓
CustomerRepository
   ↓
Database Session
```

FastAPI resolves these nested dependencies.

Dependencies are generally cached for reuse within the same request unless configured otherwise.

**Important:** Reusing one dependency value within a request does not mean it is globally shared between all requests.

## 6.5 Dependencies with `yield`

```python
async def get_db():
    async with SessionLocal() as session:
        yield session
```

Before `yield`:

Create or acquire the resource.

At `yield`:

Provide the resource to FastAPI.

After `yield`:

Resume the dependency and perform cleanup.

By default, current FastAPI request-scoped `yield` dependencies perform cleanup after the response has been sent. Function-scoped dependencies can clean up earlier.

---

# 7. Middleware

## 7.1 What Is Middleware?

Middleware runs around request processing.

Typical examples include:

- Request timing
- Request IDs
- Logging
- CORS
- Security-related headers
- Cross-cutting request/response processing

## 7.2 Timing Middleware

```python
import time
from fastapi import Request

@app.middleware("http")
async def measure_time(request: Request, call_next):
    start = time.perf_counter()

    response = await call_next(request)

    duration = time.perf_counter() - start
    response.headers["X-Process-Time"] = str(duration)

    return response
```

### Execution Flow

```text
Incoming Request
       ↓
Middleware starts timer
       ↓
call_next(request)
       ↓
Routing + dependencies + endpoint
       ↓
Response returned downstream
       ↓
Middleware adds timing header
       ↓
Response returned to client
```

`call_next()` forwards processing to the downstream application stack and returns the response.

For streaming responses, this middleware's timing measurement does not necessarily represent the full time required to transmit the response body.

## 7.3 Middleware vs Dependency Injection

| Middleware | Dependency injection |
|---|---|
| Wraps HTTP processing | Provides objects or reusable checks |
| Usually cross-cutting | Often route-specific |
| Can inspect requests/responses | Can provide typed services |
| Example: request timing | Example: database session |
| Example: correlation ID | Example: authenticated user |

Use middleware for broad HTTP-level concerns and dependencies for resources or operations needed by specific routes.

---

# 8. HTTPX and Production HTTP Calls

## 8.1 Why Use HTTPX?

Backend APIs frequently call external services such as CRMs, payment providers, and LLM APIs.

HTTPX supports synchronous and asynchronous HTTP requests.

```python
async with httpx.AsyncClient() as client:
    response = await client.get(
        "https://api.example.com/customers"
    )
```

## 8.2 Connection Pooling

Opening a network connection can involve DNS lookup, TCP connection establishment, and TLS setup.

Connection pooling allows suitable connections to be reused rather than establishing a new connection for every request.

Instead of creating a new `AsyncClient` for every outbound request, production applications commonly create one long-lived client per application process.

The client is initialized during application startup and closed during shutdown.

### Benefits

- Reduced connection setup overhead
- Better resource management
- Lower latency for repeated requests
- Configurable connection limits

Connection reuse is conditional: protocol behavior, server settings, connection availability, and other factors determine whether a particular existing connection can be reused.

## 8.3 Timeouts

A timeout prevents an operation from waiting indefinitely.

HTTPX distinguishes timeout categories including:

| Timeout | Meaning |
|---|---|
| Connect | Time allowed to establish a connection |
| Read | Time allowed while waiting for response data |
| Write | Time allowed while sending data |
| Pool | Time allowed to acquire a connection from the pool |

Example:

```python
timeout = httpx.Timeout(
    10.0,
    connect=3.0
)
```

A timeout should reflect expected service latency and user-experience requirements.

## 8.4 Semaphores

A semaphore limits how many tasks may enter a protected section concurrently.

```python
semaphore = asyncio.Semaphore(3)

async def fetch_customer(client, customer_id):
    async with semaphore:
        return await client.get(
            f"https://api.example.com/{customer_id}"
        )
```

Only three tasks using this semaphore can execute the protected block simultaneously.

Useful for:

- Limiting outbound API concurrency
- Controlling LLM requests
- Protecting downstream services
- Avoiding resource exhaustion

A semaphore limits application-level concurrency. A connection pool separately limits connection usage. They solve related but different problems.

## 8.5 Retries

Retries help recover from temporary failures such as selected network errors or transient server overload.

Good retry policies consider:

- Which errors are retryable
- Maximum attempts
- Exponential backoff
- Jitter
- Overall timeout budget
- Whether the operation is idempotent

Avoid blindly retrying every failed POST request.

Repeated writes can create duplicate records unless the operation is designed to be safely repeatable.

## 8.6 Cancellation

A task may be cancelled when a request is no longer needed or when structured concurrency shuts down related work.

```python
try:
    await do_work()
except asyncio.CancelledError:
    # Perform necessary cleanup
    raise
```

Cancellation should generally be propagated after cleanup.

Do not indiscriminately swallow `CancelledError`; doing so can interfere with structured concurrency and shutdown behavior.

---

# 9. Database Sessions and Transactions

## 9.1 Four Important Objects

| Component | Responsibility |
|---|---|
| Engine | Configures database access and manages pooling |
| Connection | Communication channel to the database |
| Session | Coordinates ORM operations and transaction state |
| Transaction | Unit of work committed or rolled back together |

## 9.2 Creating an Async SQLAlchemy Engine

```python
from sqlalchemy.ext.asyncio import (
    create_async_engine,
    async_sessionmaker,
)

engine = create_async_engine(
    DATABASE_URL,
    pool_pre_ping=True
)

SessionLocal = async_sessionmaker(
    engine,
    expire_on_commit=False
)
```

The engine manages connections and database interaction.

`SessionLocal` is a session factory.

A session is created when required, not once globally for every incoming request.

## 9.3 Database Session Dependency

```python
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db():
    async with SessionLocal() as session:
        yield session
```

The dependency provides a session and arranges its cleanup.

## 9.4 Using the Session

```python
@app.post("/customers", status_code=201)
async def create_customer(
    data: CustomerCreate,
    db: Annotated[AsyncSession, Depends(get_db)]
):
    customer = Customer(name=data.name)

    db.add(customer)

    await db.commit()
    await db.refresh(customer)

    return {
        "id": customer.id,
        "name": customer.name
    }
```

This example assumes the ORM `Customer` model and database configuration are already defined.

### What Each Operation Does

**`db.add()`**

Registers the object with the session.

**`db.flush()`**

Synchronizes pending changes with the database inside the current transaction, without committing.

**`db.commit()`**

Flushes pending changes and commits the transaction.

**`db.refresh()`**

Reloads selected object state from the database.

**`db.rollback()`**

Rolls back the current transaction.

**`db.close()`**

Releases the session's transactional and connection resources.

## 9.5 Transactions and ACID

ACID stands for:

- **Atomicity:** A transaction succeeds as a unit or rolls back.
- **Consistency:** Database constraints and transaction rules preserve valid states.
- **Isolation:** Concurrent transactions operate under defined visibility rules.
- **Durability:** Committed changes survive according to the database's durability guarantees.

Example:

```text
BEGIN

INSERT order
INSERT order_items
UPDATE inventory

COMMIT
```

If an operation fails and the transaction rolls back, its uncommitted changes are not persisted.

## 9.6 Database Session Safety

An `AsyncSession` is stateful.

Do not share the same session concurrently across independent tasks.

Good rule:

**One session per independent unit of work.**

A request-scoped session is a common design, but long-running jobs may require separate sessions and transaction scopes.

## 9.7 Common Database Mistakes

- Using one global session for all requests
- Forgetting to commit
- Holding transactions open during slow external calls
- Ignoring rollback after database errors
- Leaking sessions or connections
- Performing unnecessary queries in loops
- Assuming an ORM automatically prevents every concurrency problem

---

# 10. Backend Application Architecture

A typical FastAPI project may look like:

```text
app/
├── main.py
├── api/
│   └── customers.py
├── schemas/
│   └── customer.py
├── services/
│   └── customer_service.py
├── repositories/
│   └── customer_repository.py
├── models/
│   └── customer.py
├── db/
│   └── session.py
└── core/
    └── config.py

tests/
├── test_customers.py
└── test_services.py
```

### Responsibilities

| Layer | Responsibility |
|---|---|
| Router | HTTP handling, status codes, request/response boundaries |
| Schema | Input/output validation and serialization |
| Service | Business operations and application rules |
| Repository | Database reads and writes |
| ORM model | Database-mapped object |
| Configuration | Environment-specific settings |
| Tests | Verify intended behavior |

This is a practical organization pattern, not a mandatory FastAPI architecture.

For a small application, fewer layers may be clearer.

---

# 11. Full FastAPI Request Lifecycle

Consider:

```http
POST /customers

{
  "name": "Alex",
  "email": "alex@example.com"
}
```

### End-to-End Flow

```text
Client sends HTTP request
          │
          ▼
     Uvicorn / ASGI
          │
          ▼
       Middleware
          │
          ▼
     FastAPI routing
          │
          ▼
  Request parsing and validation
          │
          ▼
    Dependency resolution
          │
          ▼
      Route handler
          │
          ▼
     Service layer
          │
          ▼
    Repository / ORM
          │
          ▼
     PostgreSQL
          │
          ▼
     Transaction commit
          │
          ▼
     Response creation
          │
          ▼
 Middleware response processing
          │
          ▼
    Response to client
```

Dependency resolution and parameter validation can interleave rather than always occurring in a strict sequence.

Yield-dependency cleanup happens according to its configured scope; default request-scoped cleanup occurs after the response is sent.

### Important Questions

**Where does validation happen?**

FastAPI and Pydantic handle declared request validation before the route handler runs.

**Who implements business rules?**

Usually the service/application layer.

**Who communicates with PostgreSQL?**

The database access layer through SQLAlchemy or another database library.

**What happens during `await`?**

The coroutine may suspend, allowing other ready work to proceed.

**What happens after the endpoint returns?**

FastAPI serializes and validates the response as configured, middleware can process it, and resource cleanup occurs according to lifecycle rules.

---

# 12. Security and CORS

## 12.1 Authentication vs Authorization

**Authentication:** Who is making the request?

**Authorization:** What is that caller allowed to do?

For example:

```text
User logs in
     ↓
Identity verified
     ↓
Token or session established
     ↓
Request sent with credentials
     ↓
Backend validates identity
     ↓
Backend checks permissions
     ↓
Resource accessed or rejected
```

JWT is a token format; OAuth 2.0 is an authorization framework. They are related concepts but not interchangeable.

Backend services must enforce access controls rather than trusting frontend checks.

## 12.2 CORS

CORS controls whether browsers permit certain cross-origin requests to access a server's response.

Example:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    allow_methods=["GET", "POST"],
    allow_headers=["Content-Type"],
)
```

Different ports represent different origins.

**CORS is not authentication or authorization.**

Non-browser clients are not generally restricted by browser CORS enforcement.

---

# 13. Testing FastAPI Applications

## 13.1 Unit Tests

Test small pieces of logic independently.

```python
def calculate_total(price, quantity):
    return price * quantity

def test_calculate_total():
    assert calculate_total(100, 3) == 300
```

## 13.2 API Tests

Test actual HTTP behavior through the application.

```python
from fastapi.testclient import TestClient

client = TestClient(app)

def test_health():
    response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

## 13.3 Integration Tests

Test multiple components together.

Example:

```text
HTTP request
    ↓
FastAPI endpoint
    ↓
Service
    ↓
Test PostgreSQL database
    ↓
Assert stored record
```

Integration tests help detect errors that isolated unit tests miss.

## 13.4 Dependency Overrides

FastAPI allows tests to replace a dependency provider with another implementation.

This lets you substitute:

- Fake services
- Test database sessions
- Mock external clients
- Test authentication identities

You can test route behavior without relying on real third-party APIs.

## 13.5 What to Test

Cover:

- Valid inputs
- Invalid inputs
- Missing resources
- Authentication failures
- Permission failures
- Database errors
- External API timeouts
- Duplicate operations
- Response structure
- Resource cleanup

---

# 14. Observability and Debugging

## 14.1 Logs

Logs record events and failures.

Useful fields include:

```text
timestamp
request_id
route
method
status_code
duration_ms
error_type
```

Use structured logging rather than relying only on informal `print()` statements.

Never log secrets, credentials, or sensitive customer data unnecessarily.

## 14.2 Metrics

Metrics summarize system behavior.

Common examples:

- Request rate
- Error rate
- Latency percentiles (p50, p95, p99)
- Active requests
- Database pool usage
- External API latency

## 14.3 Traces

Distributed traces connect operations belonging to one request.

Example:

```text
Incoming request
    ↓
FastAPI route
    ↓
Customer service
    ↓
CRM HTTP call
    ↓
PostgreSQL query
    ↓
Response
```

A trace helps identify where latency and failures occur across components.

## 14.4 Debugging Checklist

When an API fails:

1. Identify the failing endpoint and status code.
2. Check the request body and headers.
3. Read the stack trace and application logs.
4. Determine whether the failure occurred in validation, service logic, external API access, or database access.
5. Reproduce the problem using a focused test.
6. Inspect resource cleanup and concurrency behavior.
7. Fix the underlying cause.
8. Add a regression test.

---

# 15. Frequent Production Mistakes

| Mistake | Why it matters |
|---|---|
| Blocking calls inside async routes | Can stall the event-loop thread |
| New HTTP client for every outbound request | Can lose connection pooling benefits |
| No timeouts | Requests can wait excessively |
| Unlimited concurrency | Can overwhelm downstream services |
| Retries without backoff | Can intensify an outage |
| Retrying non-idempotent writes | Can create duplicates |
| Sharing one `AsyncSession` across tasks | Unsafe concurrent session state |
| Missing commits or rollbacks | Transaction inconsistencies |
| Broad exception handling | Hides useful failure information |
| Leaking database sessions | Resource exhaustion |
| Using in-memory state as durable storage | Data disappears on restart and diverges across workers |
| Trusting frontend validation alone | Invalid or unauthorized inputs can reach backend services |
| No request IDs or tracing | Hard to diagnose production failures |

---

# 16. Important Interview Questions

### Python

1. What is the difference between mutable and immutable objects?
2. What is the difference between shallow and deep copying?
3. What are Python type hints? Do they validate values automatically?
4. When should you use a dataclass instead of Pydantic?
5. What are generators and context managers?
6. What is a decorator?

### Async Programming

7. What happens when an async function reaches `await`?
8. What is the difference between concurrency and parallelism?
9. How is a coroutine different from a task?
10. What is the difference between `gather()` and `TaskGroup`?
11. Why should blocking I/O be avoided inside an async route?
12. What happens when an async task is cancelled?

### FastAPI

13. Explain the lifecycle of a FastAPI request.
14. What does `Depends()` do?
15. What does `Annotated` mean?
16. What is the difference between middleware and dependency injection?
17. How does Pydantic validate an HTTP request?
18. What is the difference between a router, service, and repository?
19. What is a dependency using `yield`?

### Database

20. What is the difference between a database engine, connection, session, and transaction?
21. What do `add()`, `flush()`, `commit()`, `refresh()`, and `rollback()` do?
22. Why shouldn't concurrent tasks share one SQLAlchemy `AsyncSession`?
23. What happens if the database fails halfway through a transaction?
24. Why should transactions be kept reasonably short?

### Production Backend

25. Why should HTTP clients use connection pooling?
26. What is the difference between a timeout and a retry?
27. How does an asyncio semaphore limit concurrency?
28. How do you handle an external API returning `429` or `503`?
29. How would you investigate an API whose p95 latency has increased?
30. How would you test a FastAPI endpoint that depends on a database and an external CRM?

---

# 17. Final Mental Model

The most important thing to remember:

```text
                  HTTP CLIENT
                       │
                       ▼
                    UVICORN
                       │
                       ▼
                  MIDDLEWARE
                       │
                       ▼
                    FASTAPI
                       │
              ┌────────┴────────┐
              ▼                 ▼
         VALIDATION        DEPENDENCIES
              │                 │
              └────────┬────────┘
                       ▼
                  ENDPOINT
                       │
                       ▼
                   SERVICE
                       │
              ┌────────┴────────┐
              ▼                 ▼
         HTTPX CLIENT       REPOSITORY
              │                 │
              ▼                 ▼
         EXTERNAL APIs       SQLALCHEMY
                                │
                                ▼
                            POSTGRESQL
```

This is a conceptual architecture, not a mandatory execution order.

**Remember the six fundamental ideas:**

1. **Python** implements application behavior.
2. **FastAPI** maps HTTP requests to Python operations.
3. **Pydantic** validates structured data.
4. **Asyncio and HTTPX** support efficient asynchronous I/O.
5. **Dependency injection** supplies and manages application resources.
6. **SQLAlchemy and PostgreSQL** handle database operations and persistence.

If you understand how these pieces interact, you can read, review, and troubleshoot a substantial portion of typical FastAPI backend applications.

---

# 18. Official Reference Material

**Python**

- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Data Model](https://docs.python.org/3/reference/datamodel.html)
- [Asyncio Tasks](https://docs.python.org/3/library/asyncio-task.html)

**FastAPI**

- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Concurrency and Async/Await](https://fastapi.tiangolo.com/async/)
- [Dependency Injection](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [Dependencies with Yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)
- [Middleware](https://fastapi.tiangolo.com/tutorial/middleware/)
- [Testing](https://fastapi.tiangolo.com/tutorial/testing/)

**Libraries and Databases**

- [Pydantic Models](https://docs.pydantic.dev/latest/concepts/models/)
- [HTTPX Async Support](https://www.python-httpx.org/async/)
- [HTTPX Timeouts](https://www.python-httpx.org/advanced/timeouts/)
- [SQLAlchemy Session Basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)
- [SQLAlchemy Asyncio](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)

---

**Completion criterion:** You should be able to explain an HTTP request from Uvicorn through FastAPI validation, dependencies, service logic, external I/O, database transaction, response generation, and resource cleanup—without needing to memorize every line of syntax.

---

# Appendix: Where These Concepts Appear in `crm_intake`

| Notes section | Project file / day | What to look at |
|---|---|---|
| 1.1 References, mutability | Day 1 — `crm_intake/normalizer.py` | New tags list built by the list comprehension, so the input is never mutated |
| 1.4 Dataclasses | Day 2 — `normalizer.py` | `Lead` dataclass; generated `__init__` / `__repr__` |
| 1.6 Exceptions | Day 2–3 — `normalizer.py`, `batch.py` | `normalize_email` raises `ValueError`; `iter_leads` catches it with a narrowly scoped `try` |
| 2.2 Generators | Day 3 — `batch.py` | `iter_leads` pauses at `yield`, reads one line at a time |
| 2.3 Context managers | Day 3 — `batch.py` | `with open(...)` in `run_batch`; file closes when the block exits |
| 2.4 Decorators | Day 3 — `batch.py` | `log_batch` with `functools.wraps` and `finally` |
| 3, 8 Async + HTTPX | Days 4, 9–10 | Async CRM client, timeouts, retries, semaphores |
| 4–7, 13 FastAPI + tests | Days 5–6 | Endpoints, Pydantic schemas, dependencies, pytest |
| 9 Sessions + transactions | Days 7–8 | PostgreSQL schema, SQLAlchemy persistence |
| 12 Auth | Day 9 | API key authentication |
| 10, 14 Architecture + observability | Days 10–12 | Refactor, Docker Compose, case study |
