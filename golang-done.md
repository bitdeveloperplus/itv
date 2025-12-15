# Go Interview Questions & Answers

## Core Concepts & Fundamentals

### 1. Difference between const and var in Go
**Answer:**
**const**: Compile-time constant, immutable, must be initialized with literal or constant expression. Cannot use function calls.

**var**: Runtime variable, mutable, can be initialized with any expression including function calls.

**Best practice:** Use `const` for values that never change (API keys prefix, configuration defaults). Use `var` for runtime values.

---

### 2. Explain exported vs unexported identifiers in Go
**Answer:**
**Exported** (capitalized): Accessible from other packages. `type User struct{}`, `func NewUser()`.

**Unexported** (lowercase): Package-private. `type user struct{}`, `func validateUser()`.

**No keywords needed** - visibility determined by identifier casing. This enforces clean package APIs.

---

### 3. Difference between interface and struct in Go
**Answer:**
**struct**: Concrete type that holds data. Defines fields and their types.

**interface**: Abstract type that defines behavior (method signatures). Any type implementing those methods satisfies the interface implicitly.

**Key difference:** Structs define "what something is", interfaces define "what something can do".

---

### 4. When is the init() function called in Go?
**Answer:**
Called automatically after package-level variables are initialized, before `main()`. Executed once per package.

**Order**: Import dependencies → package-level var initialization → `init()` functions → `main()`.

**Use cases:** Database driver registration, config validation, one-time setup. Avoid complex logic.

---

### 5. Explain type conversion and type assertions in Go
**Answer:**
**Type conversion**: Between compatible types. `float64(intVal)`, `string(byteSlice)`.

**Type assertion**: Extracting concrete type from interface. `val, ok := i.(string)`.

**Best practice:** Always use comma-ok idiom for type assertions to avoid panics: `if val, ok := i.(string); ok { ... }`.

---

### 6. What is heap and stack in Go?
**Answer:**
**Stack**: Fast, thread-local memory for function calls, local variables. Automatically cleaned when function returns.

**Heap**: Slower, shared memory for data that escapes function scope. Garbage collected.

**Escape analysis** determines allocation. Pointers returned from functions, captured by closures, or stored in interfaces typically escape to heap.

---

### 7. Difference between string and strings.Builder in Go
**Answer:**
**string**: Immutable. Concatenation creates new strings, inefficient for loops.

**strings.Builder**: Mutable buffer for efficient string construction. Minimizes allocations.

**Performance**: Builder is 10-100x faster for building strings in loops.

---

### 8. What is the difference between map and slice in Go?
**Answer:**
**map**: Unordered key-value pairs. O(1) lookup. Reference type. Not thread-safe.

**slice**: Ordered, indexed sequence. O(1) index access. Dynamic array with capacity management.

**Initialization**: Maps require `make()` or literal. Slices can be nil and still append.

---

## Goroutines, Channels & Concurrency

### 9. What are goroutines and channels in Go?
**Answer:**
**Goroutines**: Lightweight threads managed by Go runtime. Start with `go func()`. Stack starts at 2KB.

**Channels**: Type-safe communication pipes between goroutines. `ch := make(chan int)`.

**Philosophy**: "Don't communicate by sharing memory; share memory by communicating."

---

### 10. What are channel operations and buffered channels?
**Answer:**
**Unbuffered channel**: Send blocks until receive happens. Synchronizes goroutines.

**Buffered channel**: `make(chan int, 10)`. Sends block only when buffer full. Receives block when empty.

**Use buffered** for producer/consumer patterns to decouple timing.

---

### 11. How to execute code when application is starting and stopping in Go?
**Answer:**
**Starting**: Use `init()` for package setup or `main()` for app initialization.

**Stopping**: Use signal handling with `os/signal`:
```go
c := make(chan os.Signal, 1)
signal.Notify(c, os.Interrupt, syscall.SIGTERM)
<-c // Block until signal
// Cleanup here
```

**Pattern**: Context cancellation propagates shutdown to all goroutines.

---

### 12. What is the difference between sync.WaitGroup and sync.Mutex?
**Answer:**
**sync.WaitGroup**: Wait for multiple goroutines to complete. `wg.Add(n)`, `wg.Done()`, `wg.Wait()`.

**sync.Mutex**: Mutual exclusion lock for protecting shared data. `mu.Lock()`, `mu.Unlock()`.

**Use WaitGroup** for coordination, **Mutex** for synchronization.

---

### 13. Difference between sync.Mutex and sync/atomic operations
**Answer:**
**sync.Mutex**: Lock-based, protects any critical section. Higher overhead.

**atomic**: Lock-free operations on integers/pointers. `atomic.AddInt64()`, `atomic.LoadInt32()`. Lower overhead.

**Use atomic** for simple counters/flags. Use Mutex for complex state.

---

### 14. How does context cancellation and signal handling work?
**Answer:**
**context.Context**: Carries deadlines, cancellation signals across API boundaries.

**Pattern**:
```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
// Pass ctx to functions
// Call cancel() to stop all operations
```

**Signal handling**: Trigger `cancel()` on SIGINT/SIGTERM for graceful shutdown.

---

### 15. How can you stop a goroutine from execution?
**Answer:**
**Cannot force-stop** a goroutine. Must cooperatively check cancellation:

1. **Context**: Check `ctx.Done()` in select
2. **Channel**: Use quit channel
3. **Atomic flag**: Check `atomic.LoadInt32(&stopped)`

**Best practice**: Always design goroutines to be cancellable via context.

---

## Web Development & HTTP

### 16. Explain how routing works in Go (net/http, Gin, Echo, Fiber)
**Answer:**
**net/http**: `http.HandleFunc("/path", handler)`. Simple pattern matching, no path params.

**Gin/Echo/Fiber**: Full-featured routers with path params, middleware, grouping. `r.GET("/users/:id", handler)`.

**Middleware**: Chain handlers via `http.Handler` wrapping or framework-specific methods.

---

### 17. What are middleware and in what order do they execute?
**Answer:**
**Middleware**: Functions that wrap handlers to add cross-cutting functionality (logging, auth, CORS).

**Execution order**: Registration order. First registered executes first (outer wrapper).

**Pattern**: Middleware calls `next()` to continue chain or returns to short-circuit.

---

### 18. How to add authorization to all handlers except one?
**Answer:**
**Option 1**: Apply middleware to router group, create separate route for exception.

**Option 2**: Skip logic in middleware:
```go
if r.URL.Path == "/public" {
    next(w, r)
    return
}
// Auth logic
```

**Best practice:** Use route grouping for cleaner separation.

---

### 19. How would you implement login functionality in Go?
**Answer:**
1. Validate credentials against database (hashed passwords with bcrypt)
2. Generate JWT or session token
3. Store refresh token in httpOnly cookie
4. Return access token in response body
5. Client sends access token in Authorization header

**Security**: HTTPS only, httpOnly cookies, CSRF protection, rate limiting.

---

### 20. Explain how JWT tokens work in Go
**Answer:**
**JWT**: JSON Web Token with header.payload.signature. Self-contained, stateless.

**Flow**: Server signs token with secret → Client stores → Client sends in Authorization header → Server validates signature.

**Libraries**: `github.com/golang-jwt/jwt`. Set short expiry (5-15 min), use refresh tokens for longevity.

---

### 21. Explain refresh tokens and how they work
**Answer:**
**Access token**: Short-lived (5-15 min), used for API requests.

**Refresh token**: Long-lived (7-30 days), stored in httpOnly cookie, used to get new access tokens.

**Flow**: When access token expires → send refresh token to `/refresh` endpoint → get new access/refresh pair.

**Security**: Rotate refresh tokens on each use, store hashed versions in DB.

---

### 22. How to return a file from a Go HTTP handler?
**Answer:**
```go
http.ServeFile(w, r, "/path/to/file")
// Or
w.Header().Set("Content-Type", "application/pdf")
http.ServeContent(w, r, "filename.pdf", modTime, file)
```

**ServeFile**: Handles range requests, caching headers automatically.

---

### 23. How to accept files in a Go HTTP handler?
**Answer:**
```go
r.ParseMultipartForm(10 << 20) // 10 MB max
file, header, err := r.FormFile("fieldname")
defer file.Close()
// Save to disk or cloud storage
```

**Validation**: Check file size, MIME type, scan for malware.

---

### 24. How to pass dependencies to handler functions?
**Answer:**
**Closure pattern**: Wrap handler with dependencies:
```go
func NewUserHandler(db *sql.DB) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // Use db here
    }
}
```

**Struct method pattern**: Define handler as method on struct with dependencies.

---

### 25. How would you structure REST API handlers?
**Answer:**
**Recommended structure**:
- `handlers/user.go`: HTTP handler functions
- `services/user.go`: Business logic
- `repositories/user.go`: Database access
- `models/user.go`: Data structures

**Handler responsibility**: Request parsing, validation, response formatting. Delegate logic to services.

---

## Database & GORM

### 26. What are database migrations in Go?
**Answer:**
**Migrations**: Version-controlled SQL scripts for schema changes. Up (apply) and down (rollback).

**Tools**: `golang-migrate/migrate`, `pressly/goose`, GORM AutoMigrate.

**Best practice**: Never modify existing migrations. Create new migration for changes. Apply in CI/CD pipeline.

---

### 27. What is the difference between Preload, Joins, and manual loading in GORM?
**Answer:**
**Preload**: Separate query for associations. `db.Preload("Orders").Find(&users)` → 2 queries.

**Joins**: Single query with SQL JOIN. `db.Joins("Orders").Find(&users)` → 1 query.

**Manual**: Explicit queries for associations when needed.

**Use Preload** for one-to-many, **Joins** for filtering by association, **Manual** for lazy loading.

---

### 28. How do you configure one-to-many relationships in GORM?
**Answer:**
```go
type User struct {
    ID     uint
    Orders []Order // Has many
}
type Order struct {
    ID     uint
    UserID uint // Foreign key
    User   User // Belongs to
}
```

**Convention**: `UserID` foreign key automatically recognized. Use `gorm:"foreignKey:CustomID"` for custom names.

---

### 29. What does GORM's Unscoped() do?
**Answer:**
**Unscoped()**: Bypasses soft delete filter. Queries include soft-deleted records.

**Use cases**: Permanent delete (`db.Unscoped().Delete(&user)`), restore soft-deleted records, admin views.

**Soft delete**: GORM sets `deleted_at` instead of removing row. Queries auto-filter `WHERE deleted_at IS NULL`.

---

### 30. What is the difference between First() and Take() in GORM?
**Answer:**
**First()**: Orders by primary key ASC, returns first record. `ORDER BY id ASC LIMIT 1`.

**Take()**: No ordering, returns any record. `LIMIT 1`.

**Performance**: Take() slightly faster (no sort). Use when order doesn't matter.

---

### 31. What is the difference between Create() and Save() in GORM?
**Answer:**
**Create()**: INSERT new record. Fails if primary key exists.

**Save()**: INSERT if primary key is zero, UPDATE if exists. Upsert-like behavior.

**Best practice**: Use Create() for explicit insert, Save() for update-or-create scenarios.

---

### 32. How do you execute raw SQL queries in GORM?
**Answer:**
```go
db.Raw("SELECT * FROM users WHERE id = ?", userID).Scan(&user)
db.Exec("UPDATE users SET verified = ? WHERE id = ?", true, id)
```

**Use cases**: Complex queries, performance optimization, database-specific features.

---

### 33. How do you implement soft delete in GORM?
**Answer:**
Add `gorm.DeletedAt` field to model:
```go
type User struct {
    ID        uint
    DeletedAt gorm.DeletedAt `gorm:"index"`
}
```

**Automatic behavior**: `db.Delete()` sets `deleted_at`. Queries filter soft-deleted. Use `Unscoped()` to include.

---

### 34. What is the Repository pattern with GORM?
**Answer:**
**Repository**: Abstraction layer over database operations.

**Structure**:
```go
type UserRepository interface {
    Create(user *User) error
    FindByID(id uint) (*User, error)
}
type userRepo struct { db *gorm.DB }
```

**Benefits**: Testability (mock repository), decouples business logic from ORM.

---

### 35. How to start a transaction in GORM?
**Answer:**
```go
tx := db.Begin()
if err := tx.Create(&user).Error; err != nil {
    tx.Rollback()
    return err
}
tx.Commit()
```

**Best practice**: Use `db.Transaction()` for automatic rollback on panic/error.

---

### 36. How do you optimize database queries for high-traffic workloads?
**Answer:**
1. **Indexes**: Add on frequently queried columns
2. **Select specific fields**: `db.Select("id, name")` instead of `SELECT *`
3. **Pagination**: Use `Limit()` and `Offset()`
4. **Connection pooling**: Configure `SetMaxOpenConns()`, `SetMaxIdleConns()`
5. **Caching**: Redis for hot data
6. **Read replicas**: Separate read/write connections

---

### 37. What strategies reduce N+1 queries in GORM?
**Answer:**
**Problem**: Query in loop → N+1 queries.

**Solutions**:
1. **Preload**: `db.Preload("Orders").Find(&users)` → 2 queries instead of N+1
2. **Joins**: Single query with JOIN
3. **Batch loading**: Load all associations in single query

**Detection**: Enable query logging in development.

---

## Advanced Go Concepts

### 38. Explain generics in Go (type parameters)
**Answer:**
**Generics** (Go 1.18+): Type parameters for reusable functions/types.

```go
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice { result[i] = fn(v) }
    return result
}
```

**Use cases**: Data structures, algorithms. Avoid for simple cases.

---

### 39. How does the defer statement work?
**Answer:**
**defer**: Schedules function call to execute after surrounding function returns. LIFO order.

**Common uses**: `defer file.Close()`, `defer mu.Unlock()`, cleanup resources.

**Evaluation**: Arguments evaluated immediately, call deferred.

---

### 40. What are function values and closures?
**Answer:**
**Function values**: First-class functions assigned to variables, passed as arguments.

**Closures**: Functions that capture variables from outer scope.

**Use cases**: Callbacks, dependency injection, middleware.

---

### 41. How does error handling work in Go?
**Answer:**
**Error as value**: Functions return `error` as last return value. `if err != nil { return err }`.

**No exceptions**: Explicit error checking. Forces handling at each level.

**Wrapping**: `fmt.Errorf("context: %w", err)` preserves error chain. `errors.Is()`, `errors.As()` for checking.

---

### 42. Explain composition vs embedding in Go
**Answer:**
**Composition**: Struct contains field of another type. Explicit delegation.

**Embedding**: Anonymous field promotes methods to outer type. `type Manager struct { Employee }` → Manager has Employee's methods.

**Best practice**: Prefer composition for "has-a", embedding for "is-a-kind-of".

---

### 43. How does the garbage collector work in Go?
**Answer:**
**Concurrent mark-sweep GC**: Runs concurrently with application. Stop-the-world pauses minimized.

**Phases**: Mark (identify live objects) → Sweep (reclaim dead objects).

**Tuning**: `GOGC` env variable controls GC frequency. Default 100 (GC when heap doubles).

---

### 44. What is the difference between pass-by-value and pass-by-reference?
**Answer:**
**Go is always pass-by-value**. For pointers, the pointer value (memory address) is copied.

**Effect**: Modifying pointer parameter affects original. Modifying non-pointer doesn't.

**Best practice**: Use pointers for large structs to avoid copying, or when mutation needed.

---

### 45. Explain method sets and method receivers in Go
**Answer:**
**Value receiver**: `func (u User) Name() string` → works on copies. Cannot modify.

**Pointer receiver**: `func (u *User) SetName(n string)` → works on original. Can modify.

**Method set**: Value has methods with value receivers. Pointer has both value and pointer receiver methods.

---

## Configuration & Deployment

### 46. How does configuration layering work in Go?
**Answer:**
**Layering order** (lowest to highest priority):
1. Default values in code
2. Config files (YAML/JSON)
3. Environment variables
4. Command-line flags

**Libraries**: `viper`, `envconfig`, `flag` package. Environment variables override config files.

---

### 47. How to validate configuration in Go?
**Answer:**
**Struct tags**: Use `validate` tag with `go-playground/validator`:
```go
type Config struct {
    Port int `validate:"required,min=1024,max=65535"`
}
```

**Custom validation**: Implement business rules in validation functions.

**Fail fast**: Validate on startup before accepting traffic.

---

### 48. How can you deploy a Go application?
**Answer:**
**Options**:
1. **Binary**: Single executable, cross-compile with `GOOS=linux go build`
2. **Docker**: Multi-stage build from `scratch` or `alpine`
3. **Cloud**: Deploy to AWS Lambda, Google Cloud Run, Kubernetes
4. **Process manager**: systemd, supervisor

**Best practice**: Docker for portability, static binary for simplicity.

---

### 49. How to configure logging in Go?
**Answer:**
**Structured logging**: Use `zap` or `zerolog` for JSON logs.

**Levels**: DEBUG, INFO, WARN, ERROR. Set via environment variable.

**Context**: Include request ID, user ID, timestamp. Avoid logging sensitive data (passwords, tokens).

---

### 50. What is structured logging and why use it?
**Answer:**
**Structured logging**: JSON format with key-value pairs instead of plain text.

**Benefits**: Machine-parseable, searchable in log aggregators (ELK, Splunk), consistent format.

**Example**: `{"level":"info","msg":"user created","userId":123,"timestamp":"2025-01-15T10:00:00Z"}`.

---

## Caching & Performance

### 51. Difference between in-memory cache and Redis in Go?
**Answer:**
**In-memory**: `sync.Map`, libraries like `go-cache`. Fast, no network overhead. Lost on restart. Single instance.

**Redis**: Distributed, persistent, supports advanced data structures. Network latency. Shared across instances.

**Use in-memory** for single-instance, temporary data. **Redis** for distributed systems.

---

### 52. Explain multi-level caching (L1/L2) in Go
**Answer:**
**L1 cache**: In-memory cache in application. Fastest, smallest.

**L2 cache**: Redis/Memcached. Slower than L1, faster than database. Larger, shared.

**Pattern**: Check L1 → check L2 → query database → populate caches.

---

### 53. What caching patterns do you know in Go?
**Answer:**
1. **Cache-aside**: App checks cache, loads from DB on miss, populates cache
2. **Write-through**: Write to cache and DB simultaneously
3. **Write-behind**: Write to cache, async write to DB
4. **Read-through**: Cache loads from DB automatically on miss

**Most common**: Cache-aside for read-heavy workloads.

---

### 54. What is rate limiting used for in Go?
**Answer:**
**Purpose**: Prevent abuse, ensure fair usage, protect backend from overload.

**Types**:
1. **Fixed window**: N requests per time window
2. **Sliding window**: Rolling time window
3. **Token bucket**: Refill tokens at rate, consume per request
4. **Leaky bucket**: Process requests at constant rate

**Implementation**: `golang.org/x/time/rate`, Redis for distributed limiting.

---

### 55. How to invalidate cache in Go?
**Answer:**
**Strategies**:
1. **TTL**: Expire after time duration
2. **Explicit invalidation**: Delete cache key on update/delete
3. **Event-based**: Invalidate on domain events
4. **Version-based**: Include version in cache key

**Best practice**: Combine TTL (safety net) with explicit invalidation (consistency).

---

## API Design & Documentation

### 56. How to implement API versioning in Go?
**Answer:**
**URL-based**: `/api/v1/users`, `/api/v2/users`. Clear, simple, recommended.

**Header-based**: `Accept: application/vnd.api.v1+json`. More flexible, less visible.

**Pattern**: Version at router level, maintain v1 and v2 handlers simultaneously.

---

### 57. What is Swagger/OpenAPI used for in Go?
**Answer:**
**OpenAPI**: API specification format (YAML/JSON). Describes endpoints, models, authentication.

**Benefits**: Auto-generated docs, client SDKs, request validation.

**Go tools**: `swaggo/swag` generates spec from code comments. `go-swagger` generates code from spec.

---

### 58. How to enable HSTS in Go?
**Answer:**
**HSTS**: HTTP Strict Transport Security header forces HTTPS.

```go
w.Header().Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
```

**Middleware**: Apply to all responses. Set after HTTPS is working to avoid lockout.

---

## Testing & Quality

### 59. How to implement validation in Go handlers?
**Answer:**
**Options**:
1. **Manual**: Check fields in handler
2. **Struct tags**: `validate:"required,email"` with `go-playground/validator`
3. **Custom validators**: Implement `validator.Func`

**Response**: Return 400 with detailed error messages. Don't expose internal errors.

---

### 60. How can you handle errors globally for all handlers?
**Answer:**
**Middleware pattern**:
```go
func ErrorHandler(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if err := recover(); err != nil {
                // Log and return 500
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

**Or**: Wrap handlers to return errors, handle in wrapper.

---
