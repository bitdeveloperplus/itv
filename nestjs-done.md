# NestJS Interview Questions - Refined Edition

## Core Concepts

### 1. Explain how routing works in NestJS
**Answer:** NestJS uses decorator-based routing. `@Controller('prefix')` defines the route prefix, while method decorators like `@Get()`, `@Post()` define HTTP endpoints. Routes auto-register on module load. Parameters are extracted via `@Param()`, query strings via `@Query()`, and bodies via `@Body()`, all with full TypeScript type safety.

---

### 2. What are Controllers and Providers?
**Answer:** **Controllers** handle HTTP layer - routing and request/response. **Providers** contain business logic and are injected via DI. Controllers should stay thin and delegate all business logic to Providers. This separation enables testability and reusability.

---

### 3. What is the difference between Controllers, Providers, and Middleware?
**Answer:**
- **Controllers**: Handle HTTP routing, delegate to Providers
- **Providers**: Injectable services with business logic
- **Middleware**: Execute before route handlers for cross-cutting concerns (logging, CORS, authentication)

Execution order: Middleware → Guards → Interceptors → Pipes → Controller → Interceptors → Exception Filters

---

### 4. Explain dependency injection in NestJS
**Answer:** NestJS uses constructor-based DI. Declare dependencies as constructor parameters, and the DI container auto-resolves them based on types. Providers are registered in module's `providers` array. By default, NestJS creates singletons shared across the app, enabling loose coupling and easy testing through mock injection.

---

### 5. What is the difference between @Injectable, @Controller, and @Module decorators?
**Answer:**
- `@Injectable()`: Marks classes as providers (services, repositories, factories)
- `@Controller()`: Marks classes as route handlers
- `@Module()`: Organizes providers, controllers, and imports into cohesive units

These decorators are the foundation of NestJS architecture.

---

### 6. What is the request/response lifecycle?
**Answer:**
```
Incoming Request
    ↓
Middleware (logging, body parsing, CORS)
    ↓
Guards (authentication, authorization)
    ↓
Interceptors (before - transform request, start timers)
    ↓
Pipes (validation, transformation)
    ↓
Route Handler (business logic)
    ↓
Interceptors (after - transform response, logging)
    ↓
Exception Filters (error handling)
    ↓
Response Sent
```

**Common mistake:** Pipes execute AFTER Guards, not before.

---

### 7. How to validate request inputs with class-validator?
**Answer:** Create DTOs with validation decorators (`@IsString()`, `@IsEmail()`, `@MinLength()`). Apply `ValidationPipe` globally or per route. Configure with `whitelist: true` to strip unknown properties, `forbidNonWhitelisted: true` to reject invalid requests, and `transform: true` for automatic type transformation.

---

### 8. What are Guards and when to use them?
**Answer:** Guards implement `CanActivate` interface to determine if requests should proceed. They execute AFTER middleware but BEFORE route handlers, with access to `ExecutionContext` for route-specific logic. Use for authentication, authorization, role-based access control, and feature flags.

---

### 9. What are Pipes and their use cases?
**Answer:** Pipes transform or validate data before reaching handlers. Two main uses:
1. **Transformation**: Convert types (string → number)
2. **Validation**: Ensure data meets requirements

Built-in pipes: `ParseIntPipe`, `ValidationPipe`, `ParseBoolPipe`. Execution: after Guards, before handlers.

---

### 10. What are Interceptors and their use cases?
**Answer:** Interceptors wrap route handler execution, enabling pre/post processing. They implement `NestInterceptor` with `intercept()` method receiving `ExecutionContext` and `CallHandler`. Use for response transformation, logging, caching, timeout handling, and performance monitoring. Unlike Middleware, they have access to `ExecutionContext` and can transform responses.

---

### 11. What are Exception Filters?
**Answer:** Exception Filters catch exceptions and transform them into HTTP responses. They implement `ExceptionFilter` with `catch()` method. Apply globally via `app.useGlobalFilters()` for consistent error handling. Essential for production to provide user-friendly error messages and proper logging.

---

### 12. Explain the Module system
**Answer:** Modules organize the app into cohesive blocks. Decorated with `@Module()` containing:
- `imports`: Other modules to use
- `controllers`: HTTP handlers
- `providers`: Services/business logic
- `exports`: Providers available to importing modules

Types: Feature modules (domain-specific), Shared modules (reusable), Core modules (app-wide), Global modules (`@Global()` decorator).

---

## Architecture & Design

### 13. How to structure a large NestJS application?
**Answer:** Use feature-based organization:
- `/modules` - Feature modules per domain (users, orders, payments)
- `/common` - Shared utilities (decorators, guards, pipes, filters)
- `/config` - Configuration management
- Separation: Controllers → Services → Repositories
- DTOs for API boundaries, Entities for domain models

Follow domain-driven design principles with clear module boundaries.

---

### 14. What are dynamic modules?
**Answer:** Dynamic modules accept configuration at runtime using `forRoot()` or `forFeature()` static methods that return `DynamicModule`. Use for configurable functionality like database connections, feature flags, or environment-specific setup. Enables reusable modules with different configurations.

---

### 15. Singleton vs Request-scoped providers?
**Answer:**
- **Singleton** (default): One instance per app lifetime, shared across requests
- **Request-scoped**: New instance per HTTP request, disposed after completion

Use singletons for stateless services. Use request scope for request-specific state (user context, tracking). Configure with `@Injectable({ scope: Scope.REQUEST })`. **Note:** Request scope has performance overhead.

---

### 16. How to implement role-based access control (RBAC)?
**Answer:** Combine custom decorator + Guard + metadata:
1. Create `@Roles()` decorator using `SetMetadata()`
2. Implement `RolesGuard` that uses `Reflector` to read required roles
3. Compare user roles (from JWT/request) against required roles
4. Return `true` to allow, throw `ForbiddenException` to deny

Apply with `@UseGuards(AuthGuard, RolesGuard)`.

---

### 17. How to implement custom parameter decorators?
**Answer:** Use `createParamDecorator()` factory that receives `ExecutionContext`. Extract data from request and return it. Commonly used for extracting current user (`@User()`), specific user properties (`@User('email')`), or custom request data. Cleaner than accessing `@Request()` object directly.

---

### 18. How to handle configuration management?
**Answer:** Use `@nestjs/config` package:
1. Import `ConfigModule.forRoot()` in root module
2. Load `.env` files and configuration factories
3. Validate with Joi or class-validator schemas
4. Inject `ConfigService` to access values
5. Use typed configuration classes for type safety

**Best practices:** Validate at startup, never commit `.env` files, use different configs per environment.

---

### 19. How to implement API versioning?
**Answer:** NestJS supports multiple strategies:
- **URI**: `/v1/users`, `/v2/users` (most common)
- **Header**: `Accept-Version: 1.0`
- **Media Type**: `Accept: application/vnd.api.v1+json`

Enable with `app.enableVersioning()`. Use `@Version('1')` on controllers or methods. Enables API evolution without breaking existing clients.

---

### 20. How to prevent circular dependencies?
**Answer:**
**Problem:** Module A imports Module B, Module B imports Module A.

**Solutions:**
1. **Restructure (preferred)**: Extract shared code to a third module
2. **forwardRef()**: Use `forwardRef(() => ModuleB)` to break cycle
3. **Better architecture**: Rethink dependencies - if you need forwardRef, design likely needs improvement

Circular dependencies indicate tight coupling and poor separation of concerns.

---

## Advanced Patterns

### 21. Explain CQRS pattern in NestJS
**Answer:** Command Query Responsibility Segregation separates read (queries) and write (commands) operations into different models.

**Use `@nestjs/cqrs` package:**
- Commands: Handle writes/mutations
- Queries: Handle reads
- Command/Query Handlers: Process respective operations
- Command/Query Bus: Route to handlers

**When to use:** Complex domains with different read/write requirements, event sourcing, or separate read/write databases for scalability.

---

### 22. How to implement event-driven architecture?
**Answer:** Use `@nestjs/event-emitter`:
1. Define event classes with data
2. Emit events from services using `EventEmitter2`
3. Create listeners with `@OnEvent()` decorator
4. Listeners execute asynchronously and independently

**Benefits:** Decoupling, easier to add side effects, better scalability. Services don't need to know about downstream effects.

---

### 23. How to implement background jobs with queues?
**Answer:** Use `@nestjs/bull` (Redis-based queues):
1. Register queue with `BullModule.registerQueue()`
2. **Producer**: Inject queue, add jobs with `queue.add()`
3. **Consumer**: Create `@Processor()` class with `@Process()` methods
4. Handle job processing, retries, failures

**Use cases:** Email sending, image processing, report generation, data imports. Decouples long-running tasks from HTTP requests.

---

### 24. How to implement caching effectively?
**Answer:** Multi-layer strategy:
1. **HTTP level**: `CacheInterceptor` with `@CacheKey()` and `@CacheTTL()`
2. **Service level**: Programmatic caching with `CacheManager`
3. **Database level**: Query result caching

**Key considerations:**
- Always have cache invalidation strategy
- Use appropriate TTLs based on data change frequency
- Monitor cache hit rates
- Use Redis for distributed caching

---

### 25. How to implement microservices communication?
**Answer:** Use `@nestjs/microservices` with multiple transports:
- **TCP**: Simple request-response
- **Redis**: Pub/sub patterns
- **RabbitMQ**: Advanced message queuing
- **Kafka**: Event streaming
- **gRPC**: High-performance RPC
- **NATS**: Cloud-native messaging

**Patterns:**
- `@MessagePattern()`: Request-response
- `@EventPattern()`: Publish-subscribe

Each service can use different transports based on requirements.

---

## Security & Production

### 26. How to implement authentication with JWT?
**Answer:** Use `@nestjs/passport` and `@nestjs/jwt`:
1. **Local Strategy**: Validates username/password for login
2. **JWT Strategy**: Validates JWT tokens for protected routes
3. **AuthService**: Handles credential validation and token generation
4. **Guards**: `LocalAuthGuard` for login, `JwtAuthGuard` for protected routes

Token flow: Login → Validate credentials → Generate JWT → Client stores token → Include in Authorization header for subsequent requests.

---

### 27. How to implement refresh tokens?
**Answer:** Implement dual-token system:
- **Access token**: Short-lived (5-15 min), included in all API requests
- **Refresh token**: Long-lived (7-30 days), stored securely (httpOnly cookie or database)

When access token expires, client sends refresh token to `/refresh` endpoint to get new access token.

**Security measures:** Blacklist revoked tokens, implement token rotation, store refresh tokens securely, never expose in client-side JavaScript.

---

### 28. How to handle sensitive data securely?
**Answer:**
**Never do:**
- Log passwords, tokens, PII
- Hardcode secrets
- Expose sensitive data in error messages
- Store passwords in plain text

**Always do:**
- Use environment variables for secrets
- Hash passwords with bcrypt (10+ rounds)
- Use httpOnly cookies for tokens
- Implement HTTPS in production
- Sanitize error responses
- Use parameterized queries (prevent SQL injection)
- Validate and sanitize all inputs

---

### 29. How to implement rate limiting?
**Answer:** Use `@nestjs/throttler`:
1. Configure globally: `ThrottlerModule.forRoot({ ttl: 60, limit: 10 })`
2. Apply `ThrottlerGuard` globally or per route
3. Override per route: `@Throttle(3, 60)`
4. Custom tracking: Extend `ThrottlerGuard` to track by user ID instead of IP

Essential for preventing abuse, DDoS attacks, and ensuring fair resource usage.

---

### 30. How to implement health checks?
**Answer:** Use `@nestjs/terminus`:
1. Create health controller with `HealthCheckService`
2. Add indicators: `TypeOrmHealthIndicator`, `HttpHealthIndicator`, etc.
3. Combine checks: database, Redis, external APIs, disk space
4. Expose `/health` endpoint for monitoring tools

Custom indicators can check business-specific conditions. Essential for Kubernetes liveness/readiness probes and monitoring systems.

---

## Testing & Quality

### 31. How to write unit tests in NestJS?
**Answer:** Use Jest with NestJS testing utilities:
1. Create testing module with `Test.createTestingModule()`
2. Mock dependencies using `useValue`, `useFactory`, or `useClass`
3. Get instances from module: `module.get<Service>(Service)`
4. Test in isolation with mocked dependencies
5. Verify interactions with `jest.spyOn()` and expectations

**Key:** Test business logic in services, not framework code. Aim for 80%+ coverage of service layer.

---

### 32. How to write integration/e2e tests?
**Answer:** Use `@nestjs/testing` with Supertest:
1. Create full application with `Test.createTestingModule({ imports: [AppModule] })`
2. Initialize app with middleware, pipes, etc.
3. Use `request(app.getHttpServer())` to make HTTP calls
4. Test entire request/response cycle
5. Clean up database between tests

Tests actual HTTP endpoints with real database (use test DB). Slower than unit tests but catch integration issues.

---

### 33. How to mock dependencies in tests?
**Answer:** Four approaches:
1. **useValue**: Mock object with jest functions
2. **useFactory**: Factory function returning mock
3. **useClass**: Mock class implementation
4. **overrideProvider()**: Override existing provider in compiled module

Choose based on complexity: Simple mocks use `useValue`, complex behavior uses `useClass`. For integration tests, use `overrideProvider()` to replace real services.

---

## Performance & Scalability

### 34. How to optimize database queries?
**Answer:**
1. **Select only needed fields**: Don't fetch entire entities
2. **Use indexes**: On frequently queried columns
3. **Eager vs Lazy loading**: Choose wisely for relations
4. **Pagination**: Always paginate large result sets
5. **Query builder**: For complex queries instead of multiple simple queries
6. **Connection pooling**: Configure appropriate pool size
7. **N+1 problem**: Use `leftJoinAndSelect()` or DataLoader

Monitor slow queries and optimize based on actual usage patterns.

---

### 35. How to prevent memory leaks?
**Answer:**
1. **Lifecycle hooks**: Properly clean up in `OnModuleDestroy`
2. **Clear timers**: `clearInterval()`, `clearTimeout()` in cleanup
3. **Unsubscribe observables**: Always unsubscribe from RxJS streams
4. **Avoid circular references**: Use WeakMap for caches when appropriate
5. **Request-scoped providers**: For request-specific state (auto garbage collected)
6. **Monitor memory**: Use process monitoring tools to detect leaks early

Test long-running processes under load to catch leaks before production.

---

### 36. How to implement distributed caching with Redis?
**Answer:** Use `cache-manager-redis-store`:
1. Configure `CacheModule` with Redis store
2. Use programmatically: `cacheManager.get()`, `cacheManager.set()`
3. Set appropriate TTLs based on data volatility
4. Implement cache invalidation on data updates
5. Use cache keys strategically: `user:${id}`, `posts:page:${page}`

**Benefits:** Shared cache across instances, persistence, advanced features (pub/sub). **Drawback:** Network latency compared to in-memory.

---

### 37. How to handle database transactions?
**Answer:** Use ORM transaction support:

**Method 1 - Query Runner:**
1. Create query runner: `dataSource.createQueryRunner()`
2. Start transaction: `queryRunner.startTransaction()`
3. Execute operations within transaction
4. Commit on success, rollback on error
5. Always release query runner in `finally` block

**Method 2 - @Transactional decorator** (with typeorm-transactional):
Cleaner syntax but requires additional setup.

Transactions ensure atomicity - all operations succeed or all fail.

---

## TypeScript Mastery

### 38. What are utility types and how to use them?
**Answer:** Built-in TypeScript types for transformations:
- `Partial<T>`: All properties optional (update DTOs)
- `Pick<T, K>`: Select specific properties
- `Omit<T, K>`: Remove specific properties
- `Required<T>`: All properties required
- `Record<K, V>`: Object with specific keys/values
- `ReturnType<T>`: Extract function return type
- `Awaited<T>`: Unwrap Promise type

Reduce boilerplate and enable type-safe transformations without manual type definitions.

---

### 39. How to use generics effectively?
**Answer:** Generics enable type-safe code reuse:

**Generic repository pattern:** `IRepository<T>` works with any entity
**Generic response wrapper:** `ApiResponse<T>` for consistent API responses
**Generic validation:** `Validator<T>` for type-safe validation

Benefits: Type safety, code reuse, better autocomplete. NestJS uses generics extensively in services, repositories, and pipes.

---

### 40. What are discriminated unions?
**Answer:** Type-safe way to handle multiple related types:

Define union with discriminator property (like `type` or `status`). TypeScript narrows type based on discriminator in switch/if statements.

**Use cases:**
- State management (idle, loading, success, error)
- Event handling (different event types)
- API responses (success/error variants)

Eliminates need for type assertions and provides exhaustive checking.

---

### 41. What is the difference between interface and type?
**Answer:**
**Interfaces:**
- Define object shapes
- Can be extended and merged
- Better for object contracts
- Supports declaration merging

**Types:**
- Can represent any type (unions, intersections, primitives)
- Can't be merged after declaration
- More flexible for complex types
- Required for mapped types

**Recommendation:** Use interfaces for object shapes, types for unions/intersections/utilities.

---

### 42. How does TypeScript type inference work?
**Answer:** TypeScript automatically determines types from:
- Variable initialization: `const x = 5` → `number`
- Function return values: Based on return statements
- Contextual typing: From usage context
- Generic inference: From function arguments

NestJS provides excellent inference for DI, decorators, and route handlers. Reduces need for explicit annotations while maintaining type safety. Use inference when obvious, explicit types when clarity needed.

---

### 43. What are type guards?
**Answer:** Functions that narrow types at runtime. Return type is `value is Type` (type predicate). Enable TypeScript to narrow union types in conditional blocks.

**Built-in guards:** `typeof`, `instanceof`, `in` operator
**Custom guards:** Check runtime conditions and return type predicate

Essential for working with dynamic data, API responses, and union types. Eliminates need for unsafe type assertions.

---

### 44. What is the difference between any, unknown, and never?
**Answer:**
- **any**: Disables type checking (avoid!)
- **unknown**: Type-safe alternative to `any` - requires type checking before use
- **never**: Represents values that never occur (unreachable code, exhaustive checks)

**Best practice:** Use `unknown` instead of `any` when type is truly unknown. Use `never` for exhaustive switch checks. Only use `any` when absolutely necessary (migrating JS).

---

### 45. How does TypeScript handle null and undefined?
**Answer:** With `strictNullChecks` enabled (recommended), `null` and `undefined` are distinct types requiring explicit handling.

**Handling strategies:**
- Union types: `string | null`
- Optional chaining: `user?.email?.toLowerCase()`
- Nullish coalescing: `value ?? defaultValue`
- Type guards: Check before use

Prevents common null reference errors. Essential for production TypeScript code.

---

## Common Pitfalls & Best Practices

### 46. What are common NestJS mistakes to avoid?

**1. Business logic in Controllers**
❌ Controllers should only handle HTTP concerns
✅ Delegate all logic to services

**2. Overusing @Global()**
❌ Making everything global creates tight coupling
✅ Only use for truly app-wide utilities (Config, Logger)

**3. Not using DTOs**
❌ Using `any` or direct request bodies
✅ Create validated DTOs for all endpoints

**4. Circular dependencies**
❌ Indicates poor architecture
✅ Restructure into shared module or rethink design

**5. Improper exception handling**
❌ Returning `null` or catching errors silently
✅ Throw appropriate HTTP exceptions, use Exception Filters

**6. Ignoring request scope performance**
❌ Using request scope unnecessarily
✅ Use singletons unless you need request-specific state

**7. Missing validation**
❌ Trusting client input
✅ Always validate with ValidationPipe and DTOs

---

### 47. What is the difference between @Module and @Global?
**Answer:**
- `@Module()`: Regular module requiring explicit imports
- `@Global()`: Providers available everywhere without imports

**Use @Global() only for:** ConfigModule, LoggerService, truly app-wide utilities

**Anti-pattern:** Making feature modules global creates tight coupling and makes dependencies unclear.

---

### 48. How to implement middleware?
**Answer:** Two types:

**1. Function middleware:** Simple functions with `(req, res, next)` signature
**2. Class middleware:** Implement `NestMiddleware` interface with `use()` method

Apply via `consumer.apply(Middleware).forRoutes()` in module's `configure()` method. Can apply to specific routes, exclude routes, or use wildcards.

**Use cases:** Logging, authentication, CORS, request transformation, rate limiting (though Guards/Interceptors often better).

---

### 49. What is the difference between Middleware and Interceptors?
**Answer:**
**Middleware:**
- Executes before route handlers
- Function-based or class-based
- No access to `ExecutionContext` or route metadata
- Can't transform responses (only requests)
- Closer to Express/Fastify middleware

**Interceptors:**
- Execute around route handlers (before AND after)
- Always class-based
- Access to `ExecutionContext` and route metadata
- Can transform both requests and responses
- More powerful, NestJS-specific

**When to use:** Middleware for framework-level concerns (CORS, body parsing), Interceptors for application-level concerns (logging, transformation).

---

### 50. How to manage module organization in large apps?
**Answer:**

**Structure:**
```
src/
├── modules/
│   ├── users/          (Feature module)
│   ├── orders/         (Feature module)
│   └── payments/       (Feature module)
├── common/             (Shared code)
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── config/             (Configuration)
└── main.ts
```

**Principles:**
1. Feature modules per domain (users, orders, etc.)
2. Shared module for cross-cutting concerns
3. Clear module boundaries - minimize inter-module dependencies
4. DTOs at module level, shared entities in common
5. Each module: controllers → services → repositories

**Advanced:** Consider DDD principles, bounded contexts, and hexagonal architecture for very large systems.

---

## Production Considerations

### 51. How to implement logging in production?
**Answer:** Use structured logging libraries (Winston, Pino):
1. Replace default logger: `app.useLogger(new CustomLogger())`
2. Log levels: ERROR, WARN, INFO, DEBUG
3. Structured format: JSON with context (requestId, userId, timestamp)
4. Sensitive data: Never log passwords, tokens, PII
5. External aggregation: Send to ELK, Datadog, CloudWatch
6. Performance: Async logging, appropriate log levels

Include correlation IDs for request tracing across services.

---

### 52. How to implement graceful shutdown?
**Answer:** Listen to shutdown signals:
1. `beforeApplicationShutdown()`: Triggered before shutdown
2. `onApplicationShutdown()`: Cleanup resources
3. Close database connections, flush caches, complete pending requests
4. Signal readiness to orchestrator (Kubernetes)

Enable with `app.enableShutdownHooks()`. Essential for zero-downtime deployments and proper resource cleanup.

---

### 53. How to deploy NestJS applications?
**Answer:**

**Build:** `npm run build` → creates `/dist` folder

**Deployment options:**
1. **Docker**: Containerize with multi-stage builds
2. **Traditional VM**: Use PM2 for process management
3. **Serverless**: AWS Lambda, Google Cloud Functions (with adapter)
4. **Kubernetes**: Orchestrate containers, horizontal scaling
5. **Platform-as-Service**: Heroku, Railway, Render

**Essential:**
- Environment variables for config
- Health check endpoints
- Proper logging
- Monitoring and alerting
- Database migrations strategy
- Reverse proxy (nginx) for static files

---

### 54. How to implement observability?
**Answer:** Three pillars:

**1. Logging:**
- Structured logs with context
- Correlation IDs across requests
- Aggregation (ELK stack)

**2. Metrics:**
- Request rates, latency, error rates
- Database query performance
- Memory/CPU usage
- Custom business metrics
- Tools: Prometheus, Grafana

**3. Tracing:**
- Distributed tracing across services
- Request flow visualization
- Tools: Jaeger, Zipkin, OpenTelemetry

Implement early - essential for debugging production issues.

---

### 55. What is difference between forRoot and forFeature?
**Answer:** Dynamic module pattern:

**forRoot():**
- Configure module globally
- Called once in root/core module
- Sets up shared configuration (DB connection, options)
- Returns `DynamicModule` with global providers

**forFeature():**
- Configure module for specific feature
- Called in feature modules
- Registers feature-specific providers (repositories, models)
- Uses configuration from `forRoot()`

**Example:** `TypeOrmModule.forRoot()` sets DB connection, `TypeOrmModule.forFeature([User])` registers User entity for feature module.

---

## Additional Important Topics

### 56. How does NestJS handle WebSockets?
**Answer:** Use `@nestjs/websockets` and `@nestjs/platform-socket.io`:
1. Create Gateway with `@WebSocketGateway()` decorator
2. Handle events with `@SubscribeMessage('event')`
3. Emit to clients with `@WebSocketServer()` server instance
4. Lifecycle hooks: `OnGatewayConnection`, `OnGatewayDisconnect`

Supports Socket.IO and WS adapters. Use for real-time features (chat, notifications, live updates). Can share guards, interceptors with HTTP endpoints.

---

### 57. How to implement GraphQL in NestJS?
**Answer:** Use `@nestjs/graphql`:
1. Choose approach: Code-first (decorators) or Schema-first (SDL)
2. Create resolvers with `@Resolver()` decorator
3. Define queries with `@Query()`, mutations with `@Mutation()`
4. Use DTOs/Input types for arguments
5. Leverage DataLoader to prevent N+1 queries

Integrates with existing NestJS patterns (DI, guards, interceptors). Automatic schema generation in code-first approach.

---

### 58. How to handle file operations?
**Answer:**

**Uploads:** Use `@nestjs/platform-express` with multer:
- Single file: `@UseInterceptors(FileInterceptor())`
- Multiple files: `@UseInterceptors(FilesInterceptor())`
- Access with `@UploadedFile()` or `@UploadedFiles()`
- Validate: file size, mime type, extension
- Storage: Local filesystem, S3, cloud storage

**Downloads:**
- Use `StreamableFile` from `@nestjs/common`
- Set proper headers (Content-Type, Content-Disposition)
- Stream large files to avoid memory issues

---

### 59. How does NestJS work with databases?
**Answer:** Database-agnostic with ORM integration:

**TypeORM** (SQL):
- Decorators for entities
- Repository pattern
- Migration support
- Transaction handling

**Prisma** (SQL):
- Type-safe client generation
- Modern DX with schema file
- Excellent TypeScript support

**Mongoose** (MongoDB):
- Schema-based modeling
- Middleware hooks
- Population for relations

Choose based on: database type, team expertise, performance needs, type safety requirements.

---

### 60. What are NestJS best practices for production?
**Answer:**

**Security:**
- Validate all inputs with DTOs
- Implement rate limiting
- Use helmet for security headers
- Enable CORS properly
- Hash passwords (bcrypt, 12+ rounds)
- Use environment variables for secrets
- Implement proper authentication/authorization

**Performance:**
- Enable caching strategically
- Optimize database queries
- Use connection pooling
- Implement pagination
- Monitor and profile

**Reliability:**
- Global exception filters
- Graceful shutdown
- Health checks
- Comprehensive logging
- Circuit breakers for external services

**Code Quality:**
- Use DTOs everywhere
- Keep controllers thin
- Write tests (aim for 80%+ coverage)
- Use TypeScript strict mode
- Follow SOLID principles

---

**Last Updated:** December 2024
**Total Questions:** 60 (Concise & Production-Ready)
