# Python Interview Questions & Answers

## Web Development & Frameworks

### 1. Explain routing in Python web frameworks (Flask, Django, FastAPI)
**Answer:**
**Flask**: `@app.route('/path')` decorator on functions. Blueprint organization for modules.

**Django**: URLconf patterns in `urls.py` with path converters. Class-based views for reusability.

**FastAPI**: Path decorators like `@app.get('/users/{id}')` with automatic type validation from hints.

All extract path/query parameters. FastAPI validates automatically via Pydantic.

---

### 2. What is middleware and execution order in Flask/Django/FastAPI?
**Answer:**
**Middleware**: Wraps request/response processing. Logging, auth, CORS.

**Order**: Registration order before view, reverse after. First registered executes first (outer wrapper).

**Flask**: `@app.before_request`, `@app.after_request`
**Django**: `MIDDLEWARE` setting processes sequentially
**FastAPI**: `@app.middleware()` or `Depends()` for request-scoped logic

---

### 3. How to add authentication to all endpoints except one?
**Answer:**
**Option 1**: Apply middleware to router groups, create separate route for exception.

**Option 2**: Skip logic in middleware based on path check.

**Best practice**: Use route grouping (Flask blueprints, FastAPI routers, Django URL includes) for cleaner separation.

---

### 4. How would you implement login functionality?
**Answer:**
1. Validate credentials against DB (bcrypt/argon2 hashed passwords)
2. Generate JWT or session token
3. Store refresh token in httpOnly cookie
4. Return access token in response body
5. Client sends access token in `Authorization: Bearer {token}`

**Security**: HTTPS only, httpOnly cookies, rate limiting, CSRF protection.

---

### 5. Explain JWT tokens in Python
**Answer:**
**JWT**: header.payload.signature format. Self-contained with claims (user ID, roles, expiration).

**Flow**: Server signs with secret → Client stores → Client sends in header → Server validates signature.

**Libraries**: `python-jose`, `PyJWT`. Set 5-15 min expiry, use refresh tokens for longevity.

---

### 6. Explain refresh tokens
**Answer:**
**Access token**: Short-lived (5-15 min), used for API requests.

**Refresh token**: Long-lived (7-30 days), httpOnly cookie, gets new access tokens.

**Flow**: Access expires → send refresh to `/refresh` → get new access/refresh pair.

**Security**: Rotate on each use, store hashed in DB, detect reuse attacks.

---

### 7. How to return a file from an endpoint?
**Answer:**
**Flask**: `send_file()` or `send_from_directory()`
**Django**: `FileResponse` with file object
**FastAPI**: `FileResponse` from `fastapi.responses`

Set `Content-Type` and `Content-Disposition` headers. Stream large files to avoid memory issues.

---

### 8. How to accept file uploads?
**Answer:**
**Flask**: `request.files['fieldname']`
**Django**: `request.FILES['fieldname']`
**FastAPI**: `UploadFile` type parameter

**Validation**: File size, MIME type, malware scanning before storage.

---

### 9. How to inject dependencies in FastAPI?
**Answer:**
Use `Depends()` in function parameters:
```python
def get_db(): ...
@app.get("/users")
def users(db: Session = Depends(get_db)):
```

**Pattern**: Dependencies auto-resolve per request. Chain dependencies for complex graphs.

---

### 10. How would you structure FastAPI endpoints?
**Answer:**
**Structure**:
- `routers/users.py`: Feature-specific routes with `APIRouter`
- `dependencies/auth.py`: Shared dependencies (DB, auth)
- `services/user_service.py`: Business logic
- `repositories/user_repo.py`: Database access
- `main.py`: App setup, include routers

**Pattern**: `app.include_router(users_router, prefix="/api/v1")` keeps main.py clean.

---

## Async & Concurrency

### 11. Difference between asyncio.sleep() and time.sleep()
**Answer:**
**asyncio.sleep()**: Non-blocking, yields to event loop. Other coroutines run during delay.

**time.sleep()**: Blocks entire thread. Freezes async event loops.

**Use**: `asyncio.sleep()` in async functions, `time.sleep()` only in sync code.

---

### 12. What are background tasks in Python?
**Answer:**
**Celery**: Distributed task queue with Redis/RabbitMQ. Long-running jobs, scheduled tasks, multi-server.

**FastAPI BackgroundTasks**: Simple in-process tasks for post-response work (send email).

**asyncio.create_task()**: Lightweight async tasks within event loop.

---

### 13. How to execute multiple async tasks concurrently?
**Answer:**
**asyncio.gather()**: Await multiple coroutines, get results when all complete.

**asyncio.create_task()**: Create tasks that run concurrently.

**asyncio.as_completed()**: Process results as they finish.

**asyncio.Semaphore**: Throttle concurrent operations.

---

### 14. Difference between threading.Event and threading.Condition
**Answer:**
**Event**: Simple one-to-many signaling. One thread sets, multiple wait.

**Condition**: Complex synchronization with `wait()`, `notify()`, `notify_all()`. Predicate-based waiting.

**Use Event** for simple signals, **Condition** for coordinated resource access.

---

### 15. How can you stop background tasks?
**Answer:**
**Celery**: `task.revoke()` or `task.terminate()`

**asyncio**: `task.cancel()`, handle `CancelledError`

**Pattern**: Use cancellation tokens/flags tasks check periodically for graceful shutdown.

---

## Configuration & Deployment

### 16. How does configuration layering work?
**Answer:**
**Priority order** (lowest to highest):
1. Defaults in code
2. Config files (YAML/JSON)
3. `.env` files
4. Environment variables

**Libraries**: `python-dotenv`, `pydantic-settings`. Environment overrides config files.

---

### 17. What is Pydantic Settings pattern?
**Answer:**
Strongly-typed config classes from `BaseSettings`:
```python
class Settings(BaseSettings):
    database_url: str
    api_key: str = Field(min_length=32)
```

**Features**: Auto-loads from env vars, `.env` files. Type validation, IDE autocomplete.

**Best practice**: Validate on startup, fail fast for invalid config.

---

### 18. How can you deploy a Python app?
**Answer:**
**Options**:
1. **Docker**: Multi-stage builds, deploy to Kubernetes/Cloud Run
2. **Cloud platforms**: AWS Elastic Beanstalk, Google App Engine, Azure App Service
3. **Traditional**: Gunicorn/uWSGI + Nginx, systemd/supervisor
4. **Serverless**: AWS Lambda, Cloud Functions (event-driven)

**Best practice**: Docker for portability, CI/CD pipelines for automation.

---

### 19. How to configure logging?
**Answer:**
**Structured logging**: Use `structlog` or `logging` with JSON formatters.

**Levels**: DEBUG, INFO, WARN, ERROR. Set via environment variable.

**Integration**: Cloud Logging, Sentry, ELK stack. Configure log rotation for disk management.

---

### 20. What is structured logging?
**Answer:**
**Structured**: JSON format with key-value pairs instead of plain text.

**Benefits**: Machine-parseable, searchable in log aggregators, consistent format.

**Example**: `{"level":"info","msg":"user created","userId":123,"timestamp":"2025-01-15T10:00:00Z"}`

---

## Caching & Performance

### 21. Difference between in-memory and Redis cache
**Answer:**
**In-memory** (`functools.lru_cache`, `cachetools`): Fast, single-server, lost on restart.

**Redis**: Distributed, persistent, shared across instances. Network latency.

**Use in-memory** for single-instance temporary data. **Redis** for multi-server deployments.

---

### 22. Explain multi-level caching
**Answer:**
**L1**: Local in-memory cache. Fastest, smallest.

**L2**: Redis/Memcached. Slower than L1, faster than DB. Shared.

**Pattern**: Check L1 → L2 → DB → populate caches.

---

### 23. What caching patterns do you know?
**Answer:**
1. **Cache-aside**: App checks cache, loads from DB on miss, populates
2. **Write-through**: Write to cache and DB simultaneously
3. **Write-behind**: Write to cache, async write to DB
4. **Refresh-ahead**: Proactively refresh before expiration

**Most common**: Cache-aside for read-heavy workloads.

---

### 24. What is rate limiting used for?
**Answer:**
**Purpose**: Prevent abuse, ensure fair usage, protect from DDoS.

**Types**: Fixed window, sliding window, token bucket, concurrency limiting.

**Implementation**: `slowapi`, `flask-limiter`, `django-ratelimit`, Redis for distributed.

---

### 25. How to invalidate cache?
**Answer:**
**Strategies**:
1. **TTL**: Expire after time
2. **Explicit**: Delete on update/delete
3. **Event-based**: Invalidate on domain events
4. **Version-based**: Include version in key

**Best practice**: Combine TTL (safety) with explicit invalidation (consistency).

---

## Database & ORM

### 26. What are database migrations?
**Answer:**
**Migrations**: Version-controlled SQL scripts for schema changes. Up/down scripts.

**Django**: `makemigrations`, `migrate`
**SQLAlchemy**: Alembic with `alembic upgrade head`

**Best practice**: Never modify existing migrations. Apply in CI/CD. Take backups.

---

### 27. Difference between Eager Loading, Explicit Loading, Lazy Loading
**Answer:**
**Eager** (`joinedload()`, `selectinload()`): Load relations in initial query.

**Explicit**: `session.refresh()` after initial query to load on-demand.

**Lazy** (default): Auto-loads when accessed. Causes N+1 queries.

**Use eager** to prevent N+1 issues.

---

### 28. How to configure one-to-many relationships in SQLAlchemy?
**Answer:**
```python
class User(Base):
    orders = relationship("Order", back_populates="user")
class Order(Base):
    user_id = Column(ForeignKey("users.id"))
    user = relationship("User", back_populates="orders")
```

**Pattern**: `relationship()` on both sides with `back_populates`. `ForeignKey` on child.

---

### 29. What does expire_on_commit do in SQLAlchemy?
**Answer:**
**expire_on_commit=True** (default): Expires objects after commit, forces fresh queries on next access.

**expire_on_commit=False**: Keep objects accessible without queries. Use for read-heavy scenarios.

**Trade-off**: Data freshness vs performance.

---

### 30. Difference between first() and one() in SQLAlchemy
**Answer:**
**first()**: Returns first record or `None`. Safe when multiple may exist.

**one()**: Expects exactly one. Raises `NoResultFound` or `MultipleResultsFound`.

**Use first()** when duplicates acceptable, **one()** for unique constraints.

---

### 31. Difference between commit() and flush() in SQLAlchemy
**Answer:**
**flush()**: Sends changes to DB within transaction, doesn't commit. See changes in same transaction.

**commit()**: Flushes and commits transaction. Makes changes permanent.

**Use flush()** for generated IDs before commit, **commit()** to finalize.

---

### 32. How to implement soft delete in SQLAlchemy/Django?
**Answer:**
Add `is_deleted` boolean or `deleted_at` timestamp. Filter queries to exclude deleted.

**SQLAlchemy**: Custom query with default filters or scopes.
**Django**: Custom manager with `objects = ActiveManager()`.

Override `delete()` to set flag instead of removing row.

---

### 33. What is the Repository pattern with ORMs?
**Answer:**
**Repository**: Abstraction layer over database operations.

```python
class UserRepository:
    def find_by_id(self, id: int) -> User: ...
    def save(self, user: User): ...
```

**Benefits**: Testability (mock repo), decouples business logic from ORM.

**Note**: SQLAlchemy Session already provides repository-like functionality.

---

### 34. How to optimize queries for high-traffic workloads?
**Answer:**
1. **Eager loading**: `selectinload()` to avoid N+1
2. **Indexes**: Add on frequently queried columns
3. **Select specific fields**: Don't load full entities
4. **Connection pooling**: Configure pool size
5. **Caching**: Redis for hot data
6. **Read replicas**: Separate read/write sessions

---

### 35. What strategies reduce N+1 queries?
**Answer:**
**Problem**: Query in loop → N+1 queries.

**Solutions**:
1. **selectinload()**: Separate query with IN clause
2. **joinedload()**: Single query with JOIN
3. **Django**: `select_related()` (JOIN), `prefetch_related()` (separate query)

**Detection**: Enable query logging in development.

---

## Python Language Fundamentals

### 36. Difference between const and final in Python
**Answer:**
**No true constants**. Use `UPPER_CASE` convention and `typing.Final` decorator (type checker hint).

**Immutability**: Use `frozenset`, `tuple` for immutable structures.

**Final** prevents reassignment at analysis time, not runtime.

---

### 37. What is __slots__ used for?
**Answer:**
**__slots__**: Restricts attributes to predefined set. Prevents `__dict__`, reduces memory.

**Benefits**: Performance for many instances, prevents typos.

**Trade-off**: Can't add attributes dynamically, breaks some inheritance.

---

### 38. Difference between ABC and protocols
**Answer:**
**ABC**: Abstract base classes require inheritance, use `@abstractmethod`.

**Protocols** (3.8+): Structural subtyping. Any class with matching methods satisfies protocol.

**ABC** enforces inheritance, **Protocols** enable duck typing with type checking.

---

### 39. Does Python support multiple inheritance?
**Answer:**
Yes. Class inherits from multiple bases, accesses all parent methods/attributes.

**MRO**: C3 linearization resolves method lookup order.

**Use cases**: Mixins, composition. Beware diamond problem.

---

### 40. Explain type coercion and conversion
**Answer:**
**Coercion**: Automatic conversion (`int + float` → float). Limited in Python.

**Conversion**: Explicit using `int()`, `str()`, `list()`.

**Python**: Strongly typed. Use explicit conversions for clarity.

---

### 41. Difference between string concatenation and join()
**Answer:**
**Concatenation** (`+`): Creates new strings each operation. Inefficient in loops.

**join()**: Efficient single operation. Uses internal buffer.

**Performance**: `join()` is 10-100x faster for multiple strings.

---

### 42. Difference between set and dict
**Answer:**
**set**: Unique values, no keys. Membership testing, set operations (union, intersection).

**dict**: Key-value pairs for lookups.

**Both**: Hash-based O(1) average lookups. Different purposes.

---

### 43. Explain lazy evaluation in generators
**Answer:**
**Generators**: Produce values on-demand with `yield`. Don't create all upfront.

**Benefits**: Memory efficient for large sequences, can handle infinite sequences.

**Pattern**: Generator expressions `(x for x in range(10))` use minimal memory.

---

### 44. What are the benefits of frozenset?
**Answer:**
**frozenset**: Immutable set. Hashable, thread-safe.

**Use cases**: Dictionary keys, set elements, ensure data integrity.

**Difference from set**: Can't modify after creation.

---

### 45. Name thread-safe collections
**Answer:**
**Thread-safe**: `queue.Queue`, `queue.LifoQueue`, `queue.PriorityQueue`, `collections.deque` (with locking).

**Use Queue** for producer-consumer, **deque** for double-ended operations with proper locks.

---

## Advanced Python Concepts

### 46. Explain decorators
**Answer:**
**Decorator**: Function that wraps another function, modifying behavior using `@decorator_name`.

**Common**: `@app.route()`, `@login_required`, `@property`, `@staticmethod`.

**Pattern**: Add cross-cutting concerns (auth, logging, caching) without modifying function logic.

---

### 47. How does the GC work in Python?
**Answer:**
**Reference counting**: Primary GC. Frees objects when refcount = 0.

**Cyclic GC**: Mark-and-sweep for reference cycles (objects referencing each other).

**Tuning**: `GOGC` env variable. Periodic collection cycles break cycles.

---

### 48. How does the context manager (with statement) work?
**Answer:**
**Context manager**: Implements `__enter__()` and `__exit__()`.

**with statement**: Calls `__enter__()` on entry, `__exit__()` on exit (even if exception).

**Use**: `contextlib.contextmanager` decorator or `contextlib.asynccontextmanager` for async.

---

### 49. Difference between mutable and immutable default arguments
**Answer:**
**Mutable defaults** (`def func(items=[])`): Created once at function definition. Shared across calls.

**Immutable defaults** (`def func(items=None)`): Safe, recreated each call.

**Best practice**: Use `None` for mutables, create inside: `if items is None: items = []`.

---

### 50. Explain method overloading and overriding
**Answer:**
**Overloading**: Python doesn't support (multiple methods, same name, different signatures). Simulate with `*args`, `**kwargs`, `@functools.singledispatch`.

**Overriding**: Redefine methods from base classes. Subclass version called automatically.

---

## Type Hints & Validation

### 51. Explain Optional types
**Answer:**
**Optional[T]** or **T | None** (3.10+): Type can be `T` or `None`. Equivalent to `Union[T, None]`.

**Use**: Document nullable values, enable type checker null safety.

---

### 52. Explain generics and type variables
**Answer:**
**Generics**: Type variables (`TypeVar`) for reusable type-safe code.

```python
T = TypeVar('T')
def first(items: List[T]) -> T: ...
```

**Pattern**: `Generic[T]` for classes. Type specified at usage time.

---

### 53. What is request validation in FastAPI/Pydantic?
**Answer:**
**Validation**: Automatic from type hints and Pydantic models.

**Invalid requests**: Return 422 with detailed error messages.

**Features**: Type checking, constraints (min/max, regex), custom validators.

---

### 54. What is a custom validator in FastAPI?
**Answer:**
Use `@field_validator` or `@model_validator` decorators:
```python
@field_validator('email')
def validate_email(cls, v):
    if '@' not in v: raise ValueError('Invalid email')
    return v
```

**Pattern**: Raises `ValueError` for invalid data.

---

### 55. Difference between dataclass, NamedTuple, regular class
**Answer:**
**Regular class**: Full flexibility, custom methods, mutable.

**@dataclass**: Auto-generates `__init__`, `__repr__`, comparison. Less boilerplate.

**NamedTuple**: Immutable, lightweight, hashable. Memory efficient.

**Use dataclass** for mutable containers, **NamedTuple** for immutable data.

---

## API Design & Documentation

### 56. How to implement API versioning?
**Answer:**
**URL-based**: `/api/v1/users`, `/api/v2/users`. Clear, recommended.

**Header-based**: `X-API-Version: 1` or `Accept: application/vnd.api.v1+json`.

**Pattern**: Router prefixes, maintain multiple versions simultaneously.

---

### 57. What is OpenAPI/Swagger in FastAPI?
**Answer:**
**OpenAPI**: Auto-generated API docs from code.

**Benefits**: Interactive testing (Swagger UI), client SDK generation, request validation.

**FastAPI**: Generates schemas from type hints and Pydantic models automatically.

---

### 58. How to add endpoint documentation in FastAPI?
**Answer:**
Use docstrings, Pydantic `Field(description=...)`, and route parameters:
```python
@app.get("/users", summary="List users", description="Returns all users")
def users(q: str = Query(description="Search query")):
    """Detailed endpoint description"""
```

---

### 59. How to handle exceptions globally?
**Answer:**
**Flask**: `@app.errorhandler(Exception)`
**Django**: `handler500` view or middleware
**FastAPI**: `@app.exception_handler(Exception)`

**Pattern**: Register handlers for specific types (404, 500, custom). Return consistent error responses.

---

### 60. How to handle sensitive data in logs for GDPR?
**Answer:**
**Filtering**: Middleware removes/masks sensitive fields (passwords, PII) before logging.

**Pattern**: Regex patterns or attribute-based marking. Structured logging with data classification.

**Compliance**: Log retention policies, encryption, data deletion capabilities on request.

---
