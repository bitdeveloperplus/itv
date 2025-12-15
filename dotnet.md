1. Explain how routing works in ASP NET Core

**Answer:** Routing in ASP.NET Core maps incoming HTTP requests to controller actions or endpoint handlers using route templates. The routing middleware examines the request URL against registered route patterns, extracting route values (like {id}) and matching them to the appropriate handler. Route constraints and defaults can be specified to refine matching behavior, and routing supports both convention-based (MVC) and attribute-based routing approaches.

2. What is middleware and in what order do they execute?

**Answer:** Middleware are components that form a request pipeline, each handling HTTP requests and responses sequentially. They execute in the order they're registered in `Program.cs` or `Startup.cs`, with each middleware calling the next via `await next()`. The execution flows down the pipeline for requests and back up for responses, allowing each middleware to process both incoming requests and outgoing responses.

3. How can you stop other middlewares from executing?

**Answer:** To stop middleware execution, simply don't call `await next()` or `next.Invoke()` in your middleware component. This short-circuits the pipeline, preventing subsequent middleware from executing. This pattern is commonly used in authentication middleware that rejects unauthorized requests early, or in exception handling middleware that catches errors and returns responses without continuing the pipeline.

4. What is the difference between MVC and Razor Pages?

**Answer:** MVC separates concerns into Models, Views, and Controllers, with controllers handling multiple actions and routing logic. Razor Pages combines the view and controller logic into a single PageModel class, making it more suitable for page-centric applications with simpler routing. MVC is better for complex APIs and applications requiring fine-grained control, while Razor Pages excels at traditional web applications with page-focused workflows.

5. Name 3 ways to create middleware

**Answer:** First, inline middleware using `app.Use()` with a lambda that receives `HttpContext` and `RequestDelegate`. Second, a class-based middleware implementing `IMiddleware` interface registered with `AddTransient` and used via `app.UseMiddleware<T>()`. Third, convention-based middleware class with `InvokeAsync` method that takes `HttpContext` and `RequestDelegate`, registered via `app.UseMiddleware<T>()`.

6. Explain how appsettings.json configuration layering works

**Answer:** ASP.NET Core uses a layered configuration system where multiple sources are combined, with later sources overriding earlier ones. The default order is `appsettings.json`, then `appsettings.{Environment}.json`, environment variables, command-line arguments, and user secrets. Configuration providers are registered via `IConfigurationBuilder`, and the final merged configuration is accessible through `IConfiguration` throughout the application.

7. What is the diff between Singleton, Scoped, Transient services?

**Answer:** Singleton services are created once per application lifetime and shared across all requests, making them ideal for stateless services like caches or loggers. Scoped services are created once per HTTP request and disposed at the end of that request, perfect for DbContext and request-specific state. Transient services are created fresh every time they're requested, suitable for lightweight, stateless operations that don't need to persist across calls.

8. How to use Scoped service inside a Singleton service?

**Answer:** Use `IServiceScopeFactory` injected into your Singleton service to create a new scope when needed. Call `scopeFactory.CreateScope()` to get an `IServiceScope`, then resolve the scoped service from that scope's `ServiceProvider`. Always dispose the scope when finished using `using` statement or `scope.Dispose()` to prevent memory leaks and ensure proper cleanup.

9. How to execute code when application is starting and stopping?

**Answer:** Implement `IHostedService` or inherit from `BackgroundService` and register it with `AddHostedService<T>()` to run startup/shutdown logic. Alternatively, use `IHostApplicationLifetime` events (`ApplicationStarted`, `ApplicationStopping`, `ApplicationStopped`) to register callbacks for specific lifecycle events. For simple startup tasks, you can also execute code directly in `Program.cs` after `app.Run()` or use `app.Lifetime.ApplicationStarted.Register()`.

10. What is Background Service?

**Answer:** Background Service is a base class that implements `IHostedService`, designed for long-running background tasks that execute independently of HTTP requests. It provides a `ExecuteAsync` method that runs continuously until cancellation is requested via `CancellationToken`. Background services are ideal for scheduled tasks, message queue processing, or any work that needs to run throughout the application's lifetime.

11. Name a few ways to read data from appsettings.json configuration

**Answer:** Use `IConfiguration["Section:Key"]` for direct key access with colon notation for nested values. Bind configuration sections to strongly-typed classes using `configuration.GetSection("Section").Bind(options)` or `configuration.Get<T>()`. Alternatively, use the Options Pattern with `IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>` injected into your services for type-safe, validated configuration access.

12. What is the Options Pattern?

**Answer:** The Options Pattern is a design pattern that provides strongly-typed access to configuration settings by binding configuration sections to POCO classes. Register options with `services.Configure<TOptions>(configuration.GetSection("Section"))` and inject `IOptions<TOptions>` into your services. It supports validation, change notifications via `IOptionsMonitor`, and reloading configuration without restarting the application.

13. Name the use cases for using ISnapshotMonitor and IOptionsMonitor

**Answer:** `IOptionsSnapshot<T>` provides scoped access to options that are recalculated per request, ideal for options that change between requests or when you need fresh values each time. `IOptionsMonitor<T>` provides singleton access with change notifications via `OnChange` callbacks, perfect for options that can be reloaded at runtime without restarting the application. Use `IOptionsSnapshot` for request-scoped scenarios and `IOptionsMonitor` when you need to react to configuration changes dynamically.

14. How to validate configuration?

**Answer:** Use Data Annotations on your options class and register with `services.AddOptions<TOptions>().Bind(configuration).ValidateDataAnnotations().ValidateOnStart()`. For complex validation, implement `IValidateOptions<TOptions>` and register it with `services.AddSingleton<IValidateOptions<TOptions>, MyValidator>()`. Validation runs when options are first accessed, and `ValidateOnStart()` ensures configuration is validated at application startup, failing fast if invalid.

15. What is the difference between DataAnnotations and FluentValidation?

**Answer:** Data Annotations are attributes applied directly to model properties (e.g., `[Required]`, `[MaxLength]`), providing declarative validation that's simple but limited in expressiveness. FluentValidation uses a fluent API to define validation rules in separate validator classes, offering more complex validation logic, better testability, and separation of concerns. FluentValidation is more powerful for enterprise applications requiring sophisticated validation rules, while Data Annotations are sufficient for simple scenarios.

16. Explain action filters and how you might use them with controllers?

**Answer:** Action filters are attributes that execute code before or after action methods, implementing interfaces like `IActionFilter`, `IAsyncActionFilter`, `IAuthorizationFilter`, or `IResultFilter`. They can be applied to controllers, actions, or globally via `AddControllers(options => options.Filters.Add<MyFilter>())`. Common use cases include logging, caching, authorization checks, model validation, or modifying action results before they're returned to clients.

17. Why Minimal APIs are faster than Controllers?

**Answer:** Minimal APIs have less overhead because they bypass the MVC framework's controller instantiation, action method selection, and model binding infrastructure. They use direct endpoint routing with compiled expression trees for better performance, reducing allocations and improving throughput. For simple CRUD operations, Minimal APIs can be 10-20% faster than controllers, though the difference is negligible for complex business logic scenarios.

18. How to add authorization to the project?

**Answer:** Add authentication services with `services.AddAuthentication().AddJwtBearer()` or other schemes, then add authorization with `services.AddAuthorization()`. Apply authorization policies using `[Authorize]` attributes on controllers/actions or configure global authorization with `app.UseAuthorization()`. Define policies in `AddAuthorization()` using `options.AddPolicy()` to specify requirements like roles, claims, or custom authorization handlers.

19. How to add authorization to all Controller's methods except one?

**Answer:** Apply `[Authorize]` at the controller level, then use `[AllowAnonymous]` on the specific action method you want to exclude from authorization. Alternatively, configure a global authorization filter and use `[AllowAnonymous]` on exceptions. The `[AllowAnonymous]` attribute overrides controller-level and global authorization policies, allowing unauthenticated access to that specific endpoint.

20. How would you implement Log-In functionality?

**Answer:** Create a login endpoint that validates user credentials against your user store (database, Active Directory, etc.). Upon successful authentication, generate a JWT token or session cookie using `SignInManager` or `JwtSecurityTokenHandler`, including user claims and roles. Return the token to the client, which includes it in subsequent requests via Authorization header, while implementing proper password hashing (bcrypt, Argon2) and rate limiting to prevent brute force attacks.

21. Explain how JWT tokens work

**Answer:** JWT tokens are self-contained JSON objects with three parts: header (algorithm/metadata), payload (claims like user ID, roles, expiration), and signature (cryptographic verification). The server signs the token with a secret key, and clients include it in the Authorization header as "Bearer {token}". The server validates the signature and extracts claims without needing to query a database, making JWTs stateless and scalable for distributed systems.

22. Explain Refresh tokens and how they work

**Answer:** Refresh tokens are long-lived tokens stored securely (HTTP-only cookies or database) used to obtain new access tokens when they expire. When an access token expires, the client sends the refresh token to a dedicated endpoint that validates it and issues a new access token. This pattern keeps access tokens short-lived (15-30 minutes) for security while providing seamless user experience without frequent re-authentication.

23. How would you implement an application that allows access to certain resources if a user has specific permissions?

**Answer:** Implement policy-based authorization using `AddAuthorization()` with custom policies that check user claims or permissions stored in the JWT token or user database. Create authorization handlers implementing `IAuthorizationHandler` to evaluate permission requirements, then apply `[Authorize(Policy = "PermissionName")]` attributes to controllers/actions. For fine-grained control, use resource-based authorization with `IAuthorizationService.AuthorizeAsync()` to check permissions against specific resources dynamically.

24. What is HostedService used for?

**Answer:** `IHostedService` is an interface for background tasks that run throughout the application's lifetime, independent of HTTP requests. It's used for scheduled jobs, message queue processing, health checks, cache warming, or any long-running background work. The host calls `StartAsync()` at startup and `StopAsync()` during graceful shutdown, allowing you to implement background processing logic that runs continuously.

25. Explain the difference between PeriodicTimer and await Task.Delay()

**Answer:** `PeriodicTimer` is a new .NET 6+ timer that waits asynchronously without blocking threads, automatically accounting for the time taken by your work between ticks. `Task.Delay()` simply pauses execution for a specified duration but doesn't adjust for processing time, potentially causing drift in scheduled intervals. Use `PeriodicTimer` for precise periodic execution where timing accuracy matters, and `Task.Delay()` for simple delays or when exact timing isn't critical.

26. What is HSTS?

**Answer:** HSTS (HTTP Strict Transport Security) is a security header that forces browsers to use HTTPS connections for a specified duration, preventing protocol downgrade attacks and man-in-the-middle attacks. Enable it with `app.UseHsts()` which adds the `Strict-Transport-Security` header with `max-age` directive. HSTS is crucial for production applications handling sensitive data, as it ensures all communication remains encrypted even if users attempt HTTP connections.

27. How to return a file from API Endpoint?

**Answer:** Use `Results.File()` in Minimal APIs or `File()` method in controllers, passing the file path, content type, and optional download filename. For file streams, use `File(stream, contentType, fileName)` or `PhysicalFile()` for files on disk. Set appropriate `Content-Type` headers and consider using `FileResult` with `FileDownloadName` property to suggest a filename to the client browser.

28. How to accept the file by API Endpoint?

**Answer:** Use `IFormFile` parameter in controller actions or Minimal API endpoints to receive uploaded files from multipart/form-data requests. Access file data via `file.OpenReadStream()`, `file.CopyToAsync()`, or read bytes with `file.ReadAsByteArrayAsync()`. Validate file size, content type, and scan for malware before saving to storage, using `Request.Form.Files` for multiple file uploads.

29. How to access query string parameters in API Endpoint?

**Answer:** In Minimal APIs, use parameter binding with `string? paramName` in the endpoint handler, or access via `HttpContext.Request.Query["key"]`. In controllers, use `[FromQuery]` attribute on action parameters or access `Request.Query["key"]` directly. Query string values are automatically bound to simple types, and you can specify default values or make parameters nullable for optional query parameters.

30. How to get current logged in user information?

**Answer:** Access `HttpContext.User` which contains the `ClaimsPrincipal` with user claims, identity, and authentication status. Use `User.Identity.Name` for username, `User.FindFirst(ClaimTypes.NameIdentifier)?.Value` for user ID, or `User.IsInRole("RoleName")` for role checks. In controllers, `User` property is available directly; in Minimal APIs, inject `HttpContext` or use it as a parameter to access `HttpContext.User`.

31. How to inject dependencies in Minimal APIs?

**Answer:** Dependencies are injected directly as parameters in the endpoint handler method, with the DI container automatically resolving registered services. For scoped services, ensure the endpoint is within a scope by using `app.MapGet()` which creates a scope per request. You can also access `IServiceProvider` from `HttpContext.RequestServices` or use `ServiceProviderServiceExtensions.GetRequiredService<T>()` for manual resolution when needed.

32. How would you structure your Minimal API endpoints?

**Answer:** Group related endpoints using `RouteGroupBuilder` with `app.MapGroup("/api/users")` to apply common prefixes, middleware, and authorization policies. Use extension methods to organize endpoints by feature (e.g., `app.MapUserEndpoints()`, `app.MapOrderEndpoints()`) to keep `Program.cs` clean. Consider using the REPR pattern (Request-Endpoint-Response) with separate classes for request/response DTOs and endpoint handlers to maintain separation of concerns and testability.

33. What is Output Caching?

**Answer:** Output Caching stores the entire HTTP response (headers and body) in memory or distributed cache, serving cached responses for subsequent identical requests without executing the endpoint handler. Configure with `app.UseOutputCache()` and apply `[OutputCache]` attribute or use `.CacheOutput()` in Minimal APIs with cache policies. It dramatically improves performance for expensive operations or frequently accessed data that doesn't change often, reducing server load and response times.

34. Difference between IMemoryCache and IDistributedCache?

**Answer:** `IMemoryCache` stores cached data in the local server's memory, making it fast but limited to a single server instance and lost on application restart. `IDistributedCache` stores data in external storage (Redis, SQL Server, NCache) shared across multiple server instances, enabling cache consistency in distributed systems. Use `IMemoryCache` for single-server scenarios and `IDistributedCache` for multi-server deployments, load-balanced environments, or when cache persistence is required.

35. Explain how HybridCache/FusionCache works?

**Answer:** HybridCache (or FusionCache) combines in-memory cache with distributed cache, first checking local memory for speed, then falling back to distributed cache if not found locally. It uses a two-tier approach: L1 (local memory) for ultra-fast access and L2 (distributed) for shared cache across instances. This provides the performance benefits of local caching with the consistency of distributed caching, automatically handling cache invalidation and synchronization between tiers.

36. What Caching patterns do you know?

**Answer:** Cache-Aside: application checks cache first, loads from source if miss, then populates cache. Write-Through: data is written to both cache and source simultaneously. Write-Behind: writes to cache immediately, asynchronously persists to source. Refresh-Ahead: proactively refreshes cache before expiration. These patterns balance performance, consistency, and complexity based on read/write patterns and data volatility requirements.

37. What is Rate Limiting used for and what types do you know?

**Answer:** Rate limiting prevents abuse by restricting the number of requests a client can make within a time window, protecting APIs from DDoS attacks and ensuring fair resource usage. Types include Fixed Window (requests per fixed time period), Sliding Window (rolling time window), Token Bucket (tokens refill at a rate), and Concurrency Limiting (simultaneous requests). Configure with `AddRateLimiter()` and apply policies using `[EnableRateLimiting]` attribute or `RequireRateLimiting()` in Minimal APIs.

38. How to invalidate data in OutputCache?

**Answer:** Use `IOutputCacheStore.EvictByTagAsync()` to invalidate cached entries by tags assigned during caching, or call `OutputCacheEntryExtensions.Invalidate()` with specific cache keys. Tag-based invalidation is preferred as it allows bulk invalidation of related cached items (e.g., all user-related data). Configure tags when setting cache policies using `Tag()` method, then invalidate by calling the eviction method with the appropriate tag identifier.

39. How to implement API versioning?

**Answer:** Use the `Microsoft.AspNetCore.Mvc.Versioning` package and configure with `AddApiVersioning()` and `AddVersionedApiExplorer()`. Apply versioning via URL path (`/api/v1/users`), query string (`?api-version=1.0`), headers (`api-version: 1.0`), or media type. Decorate controllers with `[ApiVersion("1.0")]` and use `MapToApiVersion` to map actions to specific versions, allowing multiple versions to coexist and clients to request their preferred version.

40. How to add API versioning to the existing API if you're not allowed to change the API URLs?

**Answer:** Use header-based or media type versioning instead of URL versioning by configuring `ApiVersionReader` to read from `HeaderApiVersionReader` or `MediaTypeApiVersionReader`. This allows versioning without changing existing URLs, as clients specify version via custom headers (e.g., `X-API-Version: 2.0`) or Accept header media types. You can also use query string versioning as a non-breaking alternative that doesn't require URL changes.

41. What is Swagger used for?

**Answer:** Swagger (OpenAPI) provides interactive API documentation that allows developers to explore, test, and understand API endpoints without reading code or separate documentation. It auto-generates documentation from your API's controllers, models, and attributes, displaying available endpoints, request/response schemas, and authentication requirements. Swagger UI enables in-browser API testing, making it invaluable for API development, testing, and client integration.

42. How to add documentation of endpoints, models and fields in Swagger?

**Answer:** Use XML comments in your code with `/// <summary>` tags on controllers, actions, and model properties, then enable XML documentation file generation in `.csproj` and configure Swagger to read it with `IncludeXmlComments()`. Apply `[ProducesResponseType]` attributes to document status codes and `[SwaggerOperation]` for endpoint descriptions. For Minimal APIs, use `WithDescription()`, `WithSummary()`, and `Produces<T>()` extension methods to add documentation.

43. How to get a connection string from the configuration?

**Answer:** Access connection strings via `IConfiguration.GetConnectionString("DefaultConnection")` which reads from the `ConnectionStrings` section in `appsettings.json`. Alternatively, use `configuration["ConnectionStrings:DefaultConnection"]` for direct access, or inject `IConfiguration` and access it throughout your application. For EF Core, connection strings are typically configured in `OnConfiguring()` or via `AddDbContext()` with `options.UseSqlServer(configuration.GetConnectionString("DefaultConnection"))`.

44. How can you deploy ASP NET Core Application?

**Answer:** Deploy as self-contained executables with `dotnet publish -c Release`, containerize with Docker and deploy to Kubernetes/Azure Container Apps, or publish to cloud platforms like Azure App Service, AWS Elastic Beanstalk, or Google Cloud Run. For on-premises, use IIS on Windows with ASP.NET Core Module, or Nginx/Apache reverse proxy on Linux. Consider using CI/CD pipelines (Azure DevOps, GitHub Actions) for automated deployments with proper staging environments.

45. How to configure logging in ASP NET Core?

**Answer:** Configure logging providers in `Program.cs` using `builder.Logging.AddConsole()`, `AddDebug()`, `AddEventSourceLogger()`, or third-party providers like Serilog, NLog. Set minimum log levels per namespace with `builder.Logging.SetMinimumLevel()` and configure `appsettings.json` with `Logging:LogLevel` sections. Use structured logging with `ILogger<T>` injected into services, and configure log filtering, formatting, and output destinations based on environment (Development vs Production).

46. What are the IHostApplicationLifetime events and how can you attach callbacks to each?

**Answer:** `IHostApplicationLifetime` provides three events: `ApplicationStarted` (fired when host fully started), `ApplicationStopping` (fired during graceful shutdown), and `ApplicationStopped` (fired after shutdown completes). Register callbacks using `app.Lifetime.ApplicationStarted.Register(() => { })` or subscribe to events with `+=` operator. These events are useful for cleanup tasks, cache warming, or coordinating shutdown of background services and connections.

47. How you can stop BackgroundService from Execution?

**Answer:** Background services respect the `CancellationToken` passed to `ExecuteAsync`, which is triggered when the application shuts down. Call `cancellationToken.ThrowIfCancellationRequested()` periodically in your loop, or use `cancellationToken.WaitHandle.WaitOne()` to wait for cancellation. For manual stopping, inject `IHostApplicationLifetime` and call `StopApplication()`, or use a custom cancellation token source that you control externally to signal the service to stop.

48. What are the default return types you can use in controller actions?

**Answer:** Controller actions can return `IActionResult` implementations like `Ok()`, `BadRequest()`, `NotFound()`, `File()`, `Redirect()`, or `View()`. They can also return specific types like `string`, `int`, custom objects (serialized as JSON), `Task<IActionResult>` for async operations, or `ActionResult<T>` for type-safe results. The framework automatically handles serialization and HTTP status codes based on the return type.

49. What is model binding and how does it work in ASP.NET Core controllers?

**Answer:** Model binding automatically maps HTTP request data (query strings, form data, route values, request body) to action method parameters and complex types. The framework uses model binders that examine parameter types, attributes like `[FromBody]`, and request content to populate objects. It supports simple types (int, string), complex types (POCOs), collections, and can be customized with custom model binders for special scenarios like parsing custom formats.

50. Explain the difference between [FromBody], [FromQuery], [FromRoute], and [FromForm] attributes.

**Answer:** `[FromBody]` binds from JSON/XML request body, typically for POST/PUT requests with complex objects. `[FromQuery]` binds from URL query string parameters (`?id=123`). `[FromRoute]` binds from route template values (`/users/{id}`). `[FromForm]` binds from form-encoded POST data (application/x-www-form-urlencoded or multipart/form-data). These attributes explicitly specify the binding source, overriding the default model binding conventions that ASP.NET Core uses.

51. What is a custom model-binder class and how do you implement one?

**Answer:** A custom model binder implements `IModelBinder` interface with `BindModelAsync()` method that receives `ModelBindingContext` and manually extracts/parses data from the request to populate the model. Register it with `ModelBinderProviders` using `services.AddControllers(options => options.ModelBinderProviders.Insert(0, new MyModelBinderProvider()))` or apply via `[ModelBinder(typeof(MyModelBinder))]` attribute. Use custom binders for complex parsing scenarios like custom date formats, encrypted values, or multi-source binding logic.

52. How do you enable or disable a controller or action? Which attribute is used?

**Answer:** Use `[ApiExplorerSettings(IgnoreApi = true)]` to hide controllers/actions from Swagger and API exploration, effectively disabling them from API documentation. Alternatively, use feature flags or conditional compilation with `#if DEBUG` to exclude code, or implement custom action filters that return `NotFound()` based on configuration. The `[ApiExplorerSettings]` attribute is the standard way to exclude endpoints from API tooling without removing the code.

53. What is Method Injection in Controller and how does it differ from constructor injection?

**Answer:** Method injection uses `[FromServices]` attribute on action method parameters to inject dependencies directly into that method, rather than constructor parameters. Constructor injection provides dependencies available to all actions in the controller, while method injection scopes dependencies to specific actions. Method injection is useful when a dependency is only needed for one action, avoiding unnecessary constructor parameters and improving action-specific isolation.

54. How do you implement validation in controller actions? How do you handle invalid models?

**Answer:** Use Data Annotations or FluentValidation on model classes, then check `ModelState.IsValid` in actions to determine if validation passed. For invalid models, return `BadRequest(ModelState)` which includes validation errors, or use `[ApiController]` attribute which automatically returns 400 with ModelState errors for invalid models. Customize validation behavior with `InvalidModelStateResponseFactory` or implement action filters to handle validation consistently across controllers.

55. Explain the lifecycle of a controller in ASP.NET Core. When is it instantiated and disposed?

**Answer:** Controllers are instantiated per HTTP request by the dependency injection container, with constructor dependencies injected at creation time. They're disposed at the end of the request after the action executes and response is sent, following the scoped service lifetime. This means each request gets a fresh controller instance, ensuring thread safety and proper isolation between concurrent requests, with disposal handled automatically by the DI container.

56. What's the difference between ControllerBase and Controller? When would you use each?

**Answer:** `ControllerBase` provides core MVC functionality (model binding, action results, HTTP context) without view support, making it ideal for API controllers. `Controller` inherits from `ControllerBase` and adds view-related features (View(), PartialView(), ViewBag, ViewData) for traditional MVC web applications. Use `ControllerBase` for Web APIs and Minimal API alternatives, and `Controller` when you need to return Razor views or use server-side rendering.

57. How can you handle exceptions globally for all controllers?

**Answer:** Use `app.UseExceptionHandler()` middleware to catch unhandled exceptions and route to error handling endpoints, or implement custom exception middleware with try-catch around `await next()`. Create exception handling filters implementing `IExceptionFilter` and register globally with `AddControllers(options => options.Filters.Add<GlobalExceptionFilter>())`. For APIs, use `ProblemDetails` for standardized error responses, and consider `UseDeveloperExceptionPage()` in development for detailed error information.

58. What is structured logging and why should you use it?

**Answer:** Structured logging outputs log messages as structured data (JSON, key-value pairs) rather than plain text, enabling better searchability, filtering, and analysis in log aggregation tools. It preserves context like user IDs, request IDs, and performance metrics as searchable fields, making debugging and monitoring more efficient. Tools like Serilog, NLog, or Application Insights can parse structured logs for advanced querying, alerting, and correlation across distributed systems.

59. How can you log request and response data for incoming HTTP requests?

**Answer:** Create custom middleware that logs request/response details using `ILogger`, capturing URL, method, headers, and optionally body content (be careful with sensitive data). Use `HttpContext.Request.EnableBuffering()` to allow reading request body multiple times, and consider using `HttpContext.Response.Body` wrapping to capture response data. Alternatively, use libraries like `Serilog.AspNetCore` with request logging middleware or `Microsoft.AspNetCore.HttpLogging` middleware for built-in HTTP logging capabilities.

60. How would you handle sensitive data in logs to ensure security and compliance (e.g., GDPR)?

**Answer:** Implement log filtering/sanitization middleware that removes or masks sensitive fields (passwords, credit cards, SSNs, PII) before logging, using regex patterns or attribute-based marking of sensitive properties. Use structured logging with data classification attributes and configure log sinks to exclude sensitive data in production environments. Implement log retention policies, encryption for log storage, and ensure compliance with regulations by auditing what's logged and providing data deletion capabilities for user data upon request.

1. What is a migration in EF Core?

**Answer:** A migration is a C# class that represents incremental changes to your database schema, generated from changes in your `DbContext` and entity models. Migrations track schema evolution over time, allowing you to version-control database changes and apply them consistently across environments. They're created with `dotnet ef migrations add MigrationName` and contain `Up()` and `Down()` methods to apply or revert schema changes.

2. How do you apply pending migrations to a database?

**Answer:** Use `dotnet ef database update` to apply all pending migrations to the database, or `context.Database.Migrate()` programmatically in your application startup. For production, use `dotnet ef database update` in deployment scripts or migrations tools, ensuring you have database backups and test migrations in staging first. The `Migrate()` method automatically applies any pending migrations when the application starts, useful for simpler deployment scenarios.

3. What is the difference between Eager Loading, Explicit Loading and Lazy loading?

**Answer:** Eager loading uses `Include()` to load related entities in the initial query, fetching everything upfront in a single database round-trip. Explicit loading calls `Load()` or `Collection()` after the initial query to load relationships on-demand when needed. Lazy loading automatically loads relationships when accessed, but requires proxies and can cause N+1 query problems; it's enabled with `UseLazyLoadingProxies()` but generally avoided in production for performance reasons.

4. What are navigation properties and why are they important?

**Answer:** Navigation properties represent relationships between entities (e.g., `Order.Customer`, `Customer.Orders`) and allow you to traverse object graphs in your code. They're crucial for expressing domain relationships and enabling EF Core to understand and manage foreign key relationships automatically. Navigation properties enable features like eager loading with `Include()`, automatic relationship fixup, and intuitive LINQ queries that mirror your domain model.

5. What is the difference between value types and reference types in EF Core mappings?

**Answer:** Value types (int, string, DateTime) are stored directly in the entity's table columns, while reference types (complex objects, owned entities) can be stored as JSON, separate tables, or embedded columns depending on configuration. Value types map one-to-one with database columns, while reference types require explicit configuration via `OwnsOne()` or `OwnsMany()` for owned entities, or separate entity configuration for related entities. EF Core handles value types automatically but requires configuration for complex reference type mappings.

6. How do you configure relationships (one-to-many, many-to-many) in EF Core models?

**Answer:** Configure one-to-many relationships using `HasMany().WithOne()` or `HasOne().WithMany()` in `OnModelCreating()`, specifying navigation properties and optional foreign keys. For many-to-many, use `HasMany().WithMany()` and EF Core creates a join table automatically, or configure it explicitly with `UsingEntity()`. Relationships can also be configured via conventions (navigation properties and foreign key properties) or Data Annotations like `[ForeignKey]` attribute.

7. How do you configure one-to-many relationships in EF Core?

**Answer:** In `OnModelCreating()`, use `entity.HasMany(e => e.Orders).WithOne(e => e.Customer).HasForeignKey(e => e.CustomerId)` to configure the relationship, navigation properties, and foreign key. Alternatively, use conventions by having a navigation property and foreign key property (`CustomerId`) in the dependent entity, and EF Core infers the relationship automatically. Configure cascade delete behavior with `OnDelete(DeleteBehavior.Cascade)` or `OnDelete(DeleteBehavior.SetNull)` as needed.

8. How does EF Core handle cascade delete behavior?

**Answer:** EF Core supports cascade delete where deleting a principal entity automatically deletes dependent entities, configured via `OnDelete(DeleteBehavior.Cascade)` in relationship configuration. Other options include `SetNull` (sets foreign key to null), `Restrict` (prevents delete if dependents exist), and `ClientSetNull` (sets null on client side). The default behavior depends on whether the relationship is required or optional, with required relationships defaulting to cascade delete.

9. What is the difference between tracked and untracked entities?

**Answer:** Tracked entities are monitored by EF Core's change tracker, which detects modifications and generates SQL updates on `SaveChanges()`. Untracked entities (via `AsNoTracking()`) are read-only snapshots that don't participate in change tracking, improving performance for read-only scenarios. Use tracking for entities you'll modify, and `AsNoTracking()` for read-only queries to reduce memory usage and improve performance, as change tracking has overhead.

10. What does AsNoTracking do and when should you use it?

**Answer:** `AsNoTracking()` disables change tracking for a query, returning entities that aren't monitored by EF Core's change tracker. Use it for read-only scenarios where you won't modify entities, as it reduces memory usage and improves query performance by eliminating tracking overhead. It's essential for high-performance read operations, reporting queries, or when you're mapping entities to DTOs and don't need EF Core to track changes.

11. What are shadow properties in EF Core?

**Answer:** Shadow properties are properties that exist in the database but aren't defined in your entity class, managed entirely by EF Core. They're useful for audit fields (CreatedDate, UpdatedBy) or foreign keys you don't want to expose in your domain model. Configure shadow properties using `Property<DateTime>("CreatedDate")` in `OnModelCreating()`, and access them via `Entry(entity).Property("ShadowProperty")` or use them in queries with `EF.Property<DateTime>(e, "CreatedDate")`.

12. How does EF Core handle concurrency conflicts?

**Answer:** EF Core uses concurrency tokens (typically a `[Timestamp]` rowversion column or `[ConcurrencyCheck]` property) to detect when an entity was modified between read and save operations. When `SaveChanges()` detects a concurrency conflict, it throws `DbUpdateConcurrencyException` with entries showing database vs. current values. Handle conflicts by catching the exception, refreshing entities, resolving conflicts (merge strategies), and retrying the save operation.

13. How do you configure indexes using the Fluent API?

**Answer:** Use `HasIndex()` in `OnModelCreating()` to create indexes: `entity.HasIndex(e => e.Email).IsUnique()` for unique indexes, or `entity.HasIndex(e => e.LastName, e => e.FirstName)` for composite indexes. Configure index properties like uniqueness, filter expressions with `HasFilter()`, or include columns with `IncludeProperties()`. Indexes improve query performance for frequently searched columns and can enforce uniqueness constraints at the database level.

14. What is the difference between FirstOrDefault and SingleOrDefault in EF queries?

**Answer:** `FirstOrDefault()` returns the first matching record or null, stopping after finding one result, while `SingleOrDefault()` expects exactly zero or one match and throws an exception if multiple records are found. Use `FirstOrDefault()` when you don't care which record is returned if multiple exist, and `SingleOrDefault()` when the query should guarantee uniqueness (e.g., by unique key). `SingleOrDefault()` has slightly more overhead as it may need to check for additional records.

15. What is the purpose of AsSplitQuery?

**Answer:** `AsSplitQuery()` splits a query with multiple `Include()` statements into separate SQL queries instead of a single query with joins, preventing cartesian explosion when loading collections. It's useful when including multiple collections (e.g., `Include(o => o.Items).Include(o => o.Payments)`) where joins would create a large result set with duplicate data. Split queries can improve performance and reduce memory usage for complex object graphs, though they result in multiple database round-trips.

16. How does EF Core translate LINQ expressions into SQL?

**Answer:** EF Core uses expression trees to represent LINQ queries as data structures that can be analyzed and translated to SQL, rather than executing as C# code. The query provider (e.g., `SqlServerQueryProvider`) walks the expression tree, identifying operations that can be translated to SQL (Where, Select, Join) versus those that must execute client-side. It generates parameterized SQL queries, executes them, and materializes results into entity instances, with client-side evaluation for operations that can't be translated.

17. What are global query filters and when are they used?

**Answer:** Global query filters are predicates automatically applied to all queries for an entity type, configured in `OnModelCreating()` with `entity.HasQueryFilter(e => e.IsDeleted == false)`. They're useful for soft delete patterns, multi-tenancy (filtering by TenantId), or security policies where certain records should be invisible to queries. Filters are applied automatically but can be ignored using `IgnoreQueryFilters()` when you need to access filtered-out data.

18. What is the difference between SaveChanges and SaveChangesAsync?

**Answer:** `SaveChanges()` is synchronous and blocks the thread until the database operation completes, while `SaveChangesAsync()` is asynchronous and returns a `Task`, allowing the thread to handle other work while waiting. Use `SaveChangesAsync()` in async controller actions or services to avoid thread blocking and improve scalability, especially under high load. Both methods detect changes, generate SQL, and execute database commands, but async is preferred in modern applications for better resource utilization.

19. How does EF Core handle enum properties in entities?

**Answer:** EF Core maps enum properties to database columns as integers (by default) or strings (with configuration), storing the underlying numeric value or string name. Configure enum storage with `Property(e => e.Status).HasConversion<string>()` for string storage or `.HasConversion<int>()` for explicit integer storage. Enums work seamlessly in LINQ queries with `Where(e => e.Status == OrderStatus.Pending)`, and EF Core translates enum comparisons to appropriate SQL comparisons.

20. What are owned types in EF Core?

**Answer:** Owned types are value objects that don't have their own identity and are always part of a parent entity, configured with `OwnsOne()` or `OwnsMany()` in `OnModelCreating()`. They're stored in the same table as the parent (by default) or a separate table, useful for modeling domain value objects like Address, Money, or complex types. Owned types enable rich domain modeling while maintaining a clean database schema, and they're automatically loaded with their parent entity.

21. How do you seed data using EF Core migrations?

**Answer:** Add data insertion logic in the `Up()` method of a migration using `migrationBuilder.InsertData()` or `migrationBuilder.Sql()` to insert seed data. Alternatively, create a separate migration specifically for seeding after your schema migrations, or use `HasData()` in `OnModelCreating()` to define seed data that EF Core includes in migrations. For production seeding, consider using `IDbInitializer` services that run on application startup rather than embedding data in migrations.

22. What is the difference between client-side and server-side evaluation?

**Answer:** Server-side evaluation executes operations (filtering, sorting, aggregations) in the database via SQL, which is efficient and scalable. Client-side evaluation occurs when EF Core can't translate a LINQ operation to SQL, so it loads data into memory and executes the operation in C#, which can be inefficient for large datasets. Avoid client-side evaluation by using translatable LINQ operations, or explicitly use `ToList()` first if client-side processing is intentional, being aware of the performance implications.

23. How do you execute raw SQL queries in EF Core?

**Answer:** Use `FromSqlRaw()` or `FromSqlInterpolated()` for queries returning entities: `context.Orders.FromSqlRaw("SELECT * FROM Orders WHERE Status = {0}", status)`. For non-entity queries, use `Database.SqlQueryRaw<T>()` or `ExecuteSqlRaw()` / `ExecuteSqlInterpolated()` for commands that don't return data. Always use parameterized queries (interpolated strings are automatically parameterized) to prevent SQL injection, and be cautious as raw SQL bypasses EF Core's change tracking and mapping.

24. How do you design an aggregate root in a DDD-based EF Core model?

**Answer:** Design aggregate roots as entities that control access to child entities, ensuring business invariants are maintained within the aggregate boundary. Configure owned entities or collections as part of the aggregate using `OwnsOne()` / `OwnsMany()`, and prevent direct access to child entities from outside the aggregate. Use private setters, factory methods, and aggregate methods that enforce business rules, ensuring the aggregate root is the only entry point for modifications, with EF Core configured to map the entire aggregate structure.

25. How do you optimize EF Core queries for high-traffic read workloads?

**Answer:** Use `AsNoTracking()` for read-only queries to eliminate change tracking overhead, implement compiled queries with `EF.CompileAsyncQuery()` for frequently executed queries, and use `AsSplitQuery()` for complex includes to avoid cartesian explosion. Add appropriate database indexes for filtered/sorted columns, consider read replicas with separate DbContexts for read operations, and use projection (`Select()`) to return only needed fields instead of full entities. Implement caching strategies (Redis, in-memory) for frequently accessed data to reduce database load.

26. What strategies do you use to reduce N+1 queries in EF Core?

**Answer:** Use `Include()` for eager loading related entities in the initial query, ensuring all needed data is fetched upfront. Use `AsSplitQuery()` when including multiple collections to avoid cartesian explosion while still loading everything efficiently. Project to DTOs with explicit joins using `Select()` to shape data in a single query, or use compiled queries and batch loading strategies to minimize database round-trips.

27. How do compiled queries improve performance in EF Core?

**Answer:** Compiled queries are pre-compiled expression trees that EF Core translates to SQL once and reuses, avoiding repeated translation overhead for frequently executed queries. Use `EF.CompileAsyncQuery()` or `EF.CompileQuery()` to create compiled query delegates that can be stored and reused. They're particularly beneficial for hot path queries executed many times, reducing CPU usage and improving response times, though they're less flexible than dynamic queries.

28. What problems arise from using AutoInclude and when should it be avoided?

**Answer:** `AutoInclude` automatically includes navigation properties in all queries, which can cause performance issues by loading unnecessary data and creating complex queries with multiple joins. It can lead to N+1-like problems in reverse (loading too much data) and makes queries less explicit, hiding performance costs. Avoid `AutoInclude` for frequently accessed entities or large object graphs; use explicit `Include()` instead to maintain control over what data is loaded and when.

29. How do you implement soft delete in EF Core?

**Answer:** Add an `IsDeleted` boolean property to entities and use a global query filter: `entity.HasQueryFilter(e => e.IsDeleted == false)` to automatically exclude deleted records from queries. Override `SaveChanges()` to set `IsDeleted = true` instead of actually deleting, or use an interceptor to handle soft deletes. To access soft-deleted records, use `IgnoreQueryFilters()` on specific queries, and ensure indexes and foreign key constraints account for soft-deleted records.

30. What is the difference between Table-per-Hierarchy, Table-per-Type and Table-perConcretye-Type inheritance ?

**Answer:** Table-per-Hierarchy (TPH) stores all entities in a single table with a discriminator column, simple but can have many nullable columns. Table-per-Type (TPT) uses separate tables for each type with foreign keys, normalized but requires joins. Table-per-Concrete-Type (TPC) has separate tables for each concrete class without inheritance relationships, avoiding joins but duplicating common columns. Choose based on query patterns: TPH for polymorphic queries, TPT for normalized data, TPC for distinct concrete types with little shared data.

31. How do you implement optimistic concurrency tokens in EF Core?

**Answer:** Add a concurrency token property (e.g., `[Timestamp]` rowversion or `[ConcurrencyCheck]` DateTime) to your entity, which EF Core uses to detect modifications. Configure with `Property(e => e.RowVersion).IsRowVersion()` or `Property(e => e.Version).IsConcurrencyToken()` in `OnModelCreating()`. When `SaveChanges()` detects the token value changed (another user modified the record), it throws `DbUpdateConcurrencyException`, which you handle by refreshing and retrying or implementing conflict resolution logic.

32. How does connection pooling behave in EF Core?

**Answer:** EF Core uses ADO.NET connection pooling managed by the database provider (e.g., SqlConnection pooling), which maintains a pool of open database connections that are reused across requests. Connections are automatically returned to the pool after use, reducing the overhead of establishing new connections. Configure pool size via connection string parameters (`Max Pool Size`, `Min Pool Size`), and ensure proper disposal of DbContext to return connections promptly, as connection leaks can exhaust the pool.

33. How do you use interceptors to customize EF Core behavior?

**Answer:** Create a class implementing `IDbCommandInterceptor`, `ISaveChangesInterceptor`, or other interceptor interfaces, overriding methods like `Executing`, `Executed`, or `SavingChanges`. Register interceptors with `AddInterceptors()` in `OnConfiguring()` or via `AddDbContext()` options. Use interceptors for logging SQL commands, modifying commands before execution, implementing audit trails, or adding custom behavior like automatic timestamp updates, with access to command text, parameters, and execution context.

34. What is the difference between tracking graphs and attaching detached entities?

**Answer:** Tracking graphs refer to EF Core's change tracker maintaining relationships between entities and their navigation properties, ensuring referential consistency. Attaching detached entities uses `Attach()` or `Entry().State = EntityState.Modified` to bring entities from outside the context into tracking, useful when receiving entities from APIs or other sources. The tracking graph maintains the full relationship structure, while attaching requires you to manage entity states and relationships manually, with `Attach()` marking all entities as `Unchanged` by default.

35. Do you use Repository pattern with EF Core?

**Answer:** EF Core's `DbSet<T>` and `DbContext` already provide repository-like functionality, making an additional repository layer often unnecessary and adding abstraction without clear benefits. However, repository pattern can be useful for complex applications needing to abstract data access for testing, supporting multiple data sources, or implementing CQRS with separate read/write models. Consider whether the added complexity justifies the benefits; many teams find `DbContext` sufficient and use it directly with proper unit of work patterns.

36. What is the UnitOfWork pattern and how is it related to EF Core?

**Answer:** The Unit of Work pattern ensures all changes within a business transaction are committed atomically, and EF Core's `DbContext` implements this pattern inherently. `SaveChanges()` commits all tracked changes in a single transaction, and you can explicitly control transactions with `BeginTransaction()` for multi-step operations. The pattern ensures data consistency by grouping related operations, and EF Core's change tracker maintains the unit of work boundary, making additional UoW abstractions often unnecessary.

37. How to start a transaction in EF Core?

**Answer:** Use `context.Database.BeginTransaction()` which returns a `IDbContextTransaction`, then execute multiple operations and call `transaction.Commit()` to commit or `transaction.Rollback()` to abort. Alternatively, use `context.Database.ExecuteSqlRaw()` within a transaction scope, or leverage `SaveChanges()` which automatically uses a transaction. For distributed transactions across multiple contexts, use `TransactionScope` (with limitations) or implement saga patterns for complex distributed scenarios.

38. How do you handle transactional boundaries across multiple DbContexts?

**Answer:** Use `TransactionScope` with `TransactionScopeAsyncFlowOption.Enabled` to coordinate transactions across multiple `DbContext` instances, though this has limitations and may promote to distributed transactions. Alternatively, share a single `DbContext` across related operations, or use database-level transactions by sharing connection strings and managing transactions externally. For microservices, implement saga patterns or eventual consistency rather than distributed transactions, as distributed transactions are complex and often avoided in modern architectures.

39. How do you implement read/write separation using multiple DbContexts (CQRS)?

**Answer:** Create separate `DbContext` classes for reads and writes, with read context using `AsNoTracking()` and optimized for queries, while write context handles mutations. Configure read context to point to read replicas and write context to primary database, or use the same database with different configurations. Implement CQRS by separating command and query handlers, each using their appropriate context, with the read context focused on performance and the write context on change tracking and business rule enforcement.

40. How do you apply migrations in production?

**Answer:** Use `dotnet ef database update` in deployment scripts or CI/CD pipelines, ensuring migrations are tested in staging first and database backups are taken before applying. For zero-downtime deployments, design migrations to be backward-compatible (additive changes first, then data migrations, then removals), or use blue-green deployments. Consider using migration tools like FluentMigrator or DbUp for more control, and always have rollback plans (`dotnet ef database update PreviousMigration`) in case issues arise.

1. Difference between readonly vs const

**Answer:** `const` values are compile-time constants that must be initialized at declaration and are replaced with literal values during compilation, while `readonly` fields are runtime constants initialized in constructors and can have different values per instance. `const` can only be used with primitive types and must be determinable at compile time, whereas `readonly` can be used with any type and assigned once at runtime. Use `const` for true mathematical constants, and `readonly` for instance-specific or computed values that are set during object construction.

2. What is a sealed keyword used for?

**Answer:** `sealed` prevents a class from being inherited or a method from being overridden in derived classes, providing performance optimizations and design constraints. Sealed classes enable compiler optimizations like devirtualization and prevent unintended inheritance that could break class invariants. Use `sealed` when you want to explicitly prevent extension, improve performance in hot paths, or enforce that your class design is complete and shouldn't be subclassed.

3. Name all the access modifiers for types

**Answer:** `public` (accessible from anywhere), `internal` (accessible within the same assembly), `private` (only within the containing type), `protected` (accessible to derived classes), `protected internal` (accessible to derived classes or same assembly), and `private protected` (accessible to derived classes within the same assembly). For types themselves (classes, structs), only `public` and `internal` are valid, as types can't be `private` or `protected` unless they're nested types.

4. Difference between interface and abstract class

**Answer:** Interfaces define contracts without implementation (C# 8+ allows default implementations), support multiple inheritance, and can't contain fields or constructors. Abstract classes can have both abstract and concrete members, support single inheritance, and can contain fields, constructors, and access modifiers. Use interfaces for defining capabilities and contracts, and abstract classes when you need to share common implementation or state among related types, with interfaces preferred for most scenarios due to flexibility.

5. When is a static constructor called?

**Answer:** A static constructor is called automatically before the first instance of the class is created or any static member is accessed, and it's guaranteed to run only once per application domain. It executes in a thread-safe manner, and you can't call it explicitly or control its timing beyond the first access. Use static constructors to initialize static fields that require complex initialization logic or to perform one-time setup tasks for the type.

6. How to create an extension method?

**Answer:** Create a static class with static methods, where the first parameter uses `this` keyword to specify the type being extended: `public static string MyMethod(this string str) { }`. Extension methods must be in a non-nested, non-generic static class and are brought into scope with `using` directives for the namespace containing the extension class. They're syntactic sugar that allows calling instance methods on types you don't own, resolved at compile time.

7. Does C# support multiple class inheritance?

**Answer:** No, C# supports single inheritance for classes, meaning a class can inherit from only one base class. However, C# supports multiple interface implementation, allowing a class to implement multiple interfaces, which provides some benefits of multiple inheritance without the complexity. This design prevents the diamond problem and ambiguity issues that arise with multiple inheritance in languages like C++.

8. Explain boxing and unboxing

**Answer:** Boxing converts a value type to a reference type (object) by wrapping it in an object on the heap, while unboxing extracts the value type from the object back to the stack. Boxing occurs implicitly when assigning value types to `object` or interface types, and unboxing requires explicit casting. Both operations have performance overhead (heap allocation for boxing, type checking for unboxing), so avoid unnecessary boxing/unboxing in performance-critical code, especially in loops.

9. What is heap and stack?

**Answer:** The stack is a fast, LIFO memory region storing value types, method parameters, and local variables with automatic cleanup when methods exit. The heap is a larger, slower memory region storing reference type objects that persist until garbage collected, with objects accessed via references stored on the stack. Value types live on the stack (unless boxed or in reference types), while reference type instances live on the heap with references on the stack pointing to them.

10. Difference between string and StringBuilder

**Answer:** `string` is immutable, meaning each operation creates a new string object, making concatenation in loops inefficient due to repeated allocations. `StringBuilder` is mutable and uses an internal buffer that grows as needed, allowing efficient string construction through `Append()` methods without creating intermediate strings. Use `string` for simple concatenations or when immutability is desired, and `StringBuilder` for building strings in loops or when performing many modifications, as it significantly reduces memory allocations.

11. How to create a date with a specific timezone?

**Answer:** Use `TimeZoneInfo.ConvertTime()` to convert between timezones, or create `DateTimeOffset` which includes timezone information explicitly. For specific timezone creation, use `TimeZoneInfo.FindSystemTimeZoneById("Eastern Standard Time")` and `TimeZoneInfo.ConvertTimeFromUtc(utcDateTime, timeZone)`. Prefer `DateTimeOffset` over `DateTime` when timezone matters, as it unambiguously represents a point in time, avoiding the ambiguity of `DateTime.Kind`.

12. How to change current culture?

**Answer:** Set `Thread.CurrentThread.CurrentCulture` and `CurrentUICulture` for the current thread, or use `CultureInfo.DefaultThreadCurrentCulture` for all new threads. In ASP.NET Core, configure culture in middleware using `RequestLocalizationOptions` and `app.UseRequestLocalization()`, which sets culture per request based on headers, query strings, or cookies. Culture affects formatting (dates, numbers) and `CurrentUICulture` affects resource file lookups for localization.

13. What is the difference between HashSet and Dictionary?

**Answer:** `HashSet<T>` stores unique values without keys, optimized for membership testing (`Contains()`), while `Dictionary<TKey, TValue>` stores key-value pairs for fast key-based lookups. Use `HashSet` when you only need to check if an item exists or maintain a unique collection, and `Dictionary` when you need to associate values with keys for retrieval. Both use hash-based lookups for O(1) average-case performance, but serve different purposes based on whether you need key-value relationships.

14. What is the purpose of the method ToLookup?

**Answer:** `ToLookup()` creates an immutable lookup table (like a dictionary of lists) that groups elements by a key and allows multiple values per key, with efficient key-based access. Unlike `GroupBy()` which is deferred, `ToLookup()` executes immediately and materializes results, making it suitable when you need to access the grouped data multiple times. It's useful for creating indexes or grouping data that will be queried repeatedly, as lookups are optimized for key-based access.

15. Does LINQ Cast<T> method create a new object?

**Answer:** No, `Cast<T>()` doesn't create new objects; it performs a type cast on existing objects, assuming all elements can be cast to the target type (throws `InvalidCastException` if not). It's similar to `(T)obj` casting but works on collections, and it's deferred execution like other LINQ operators. Use `Cast<T>()` when you know all elements are of the target type, or `OfType<T>()` if you want to filter and cast only compatible elements.

16. Explain deferred execution in LINQ

**Answer:** Deferred execution means LINQ queries aren't executed when defined, but only when enumerated (via `foreach`, `ToList()`, etc.), allowing query composition and optimization. The query expression is stored as an expression tree or delegate chain, and execution is deferred until materialization, enabling efficient query building and single enumeration of data sources. This allows chaining multiple LINQ operators without multiple passes over data, with execution triggered by "terminal" operators like `ToList()`, `First()`, or `Count()`.

17. How does the ImmutableList work?

**Answer:** `ImmutableList<T>` is an immutable collection that returns new instances when modified, rather than modifying the existing list, ensuring thread safety and preventing accidental mutations. Operations like `Add()` return a new `ImmutableList` with the added item, while the original remains unchanged, using structural sharing to minimize memory overhead. It's useful for functional programming, concurrent scenarios, or when you need to guarantee that a collection won't change after being passed to other code.

18. What are the benefits of using Frozen collections?

**Answer:** Frozen collections (`FrozenDictionary`, `FrozenSet`) are immutable collections optimized for fast read performance and memory efficiency, with lookup operations faster than regular immutable collections. They're ideal for static or rarely-changing data that's read frequently, as they trade write performance (they're immutable after creation) for superior read performance. Use them for configuration data, lookup tables, or any scenario where you have stable data that needs fast, thread-safe access without modification.

19. Name thread safe collections

**Answer:** `ConcurrentDictionary<TKey, TValue>`, `ConcurrentQueue<T>`, `ConcurrentStack<T>`, `ConcurrentBag<T>`, and `BlockingCollection<T>` are thread-safe collections in `System.Collections.Concurrent`. They use lock-free or fine-grained locking algorithms for better performance than wrapping regular collections with locks. Use them when multiple threads need to access collections concurrently, as they're designed for high-performance concurrent scenarios without requiring external synchronization.

20. How to perform a lock for asynchronous code?

**Answer:** Use `SemaphoreSlim` with `await semaphore.WaitAsync()` for async-compatible locking, as `lock` statements don't work with `await` and can cause deadlocks. `SemaphoreSlim` provides both synchronous (`Wait()`) and asynchronous (`WaitAsync()`) methods, making it suitable for async code paths. Alternatively, use `AsyncLock` libraries or implement async-compatible locking patterns, avoiding `Monitor.Enter()` / `lock` in async methods as they can block threads and reduce scalability.

21. Name all the ways for creating a new thread

**Answer:** Use `new Thread(() => { })` with `Start()`, `Task.Run()` for thread pool threads (preferred), `ThreadPool.QueueUserWorkItem()` for background work, or `Task.Factory.StartNew()` for more control. For long-running tasks, use `Task.Run()` with `TaskCreationOptions.LongRunning`, or implement `IHostedService` / `BackgroundService` in ASP.NET Core. Prefer `Task.Run()` and async/await over direct `Thread` creation, as it uses the thread pool efficiently and integrates better with modern async patterns.

22. How to execute multiple async tasks at once?

**Answer:** Use `Task.WhenAll(tasks)` to await all tasks concurrently and get results when all complete, or `Task.WhenAny(tasks)` to proceed when the first task completes. For processing with concurrency limits, use `Parallel.ForEachAsync()` or `SemaphoreSlim` to throttle concurrent operations. `Task.WhenAll()` is ideal when you need all results, while `WhenAny()` is useful for timeout scenarios or taking the first available result from multiple sources.

23. Explain Inheritance vs Composition

**Answer:** Inheritance creates an "is-a" relationship where a derived class inherits behavior and state from a base class, while composition creates a "has-a" relationship where a class contains instances of other classes. Inheritance can lead to tight coupling and fragile base class problems, while composition provides more flexibility and follows the "favor composition over inheritance" principle. Use inheritance when there's a clear hierarchical relationship and shared behavior, and composition when you need to combine capabilities from multiple sources or want looser coupling.

24. Difference between class vs record vs struct

**Answer:** Classes are reference types with identity equality by default, mutable unless designed otherwise, and stored on the heap. Records are reference types (or value types with `record struct`) with value-based equality, immutability support via `init` properties, and built-in `with` expressions for non-destructive mutation. Structs are value types with value semantics, stored on the stack, and best for small, immutable data types. Use classes for entities with identity, records for value objects and DTOs, and structs for small, performance-critical value types.

25. What are ref structs used for?

**Answer:** `ref struct` types are stack-only value types that can't be boxed, stored on the heap, or used as array elements, ensuring they remain on the stack for performance. They're used for high-performance scenarios like `Span<T>` and `ReadOnlySpan<T>` which provide safe, zero-copy access to memory. Use `ref struct` when you need stack-only semantics to prevent heap allocations, typically for low-level performance optimizations or working with unmanaged memory safely.

26. Name the two forms of records

**Answer:** Positional records use primary constructor syntax: `record Person(string Name, int Age);` which automatically creates properties, constructor, and deconstruction. Traditional records use property syntax: `record Person { public string Name { get; init; } }` with explicit property definitions. Both forms support value equality, `with` expressions, and immutability, but positional records are more concise for simple data transfer objects, while traditional records offer more control over property definitions.

27. What is "with" keyword used for?

**Answer:** The `with` keyword creates a copy of a record or struct with specified properties changed, enabling non-destructive mutation: `var newPerson = person with { Name = "John" }`. It's only available for records and structs, creating a new instance while copying unchanged properties from the original. This pattern is essential for immutable data structures, allowing you to "modify" records without mutating the original, which is crucial for functional programming and thread safety.

28. What is the purpose of Primary Constructors?

**Answer:** Primary constructors (C# 12+) allow defining constructor parameters directly in the class/struct/record declaration, automatically creating fields or properties and reducing boilerplate code. They simplify constructor definitions, especially for records and simple classes, by eliminating the need for explicit constructor bodies and property assignments. Primary constructors make code more concise and are particularly useful for dependency injection, where constructor parameters are directly available throughout the class as private fields.

29. Explain how Nullable Reference Types work

**Answer:** Nullable Reference Types (NRT) is a C# feature that treats reference types as non-nullable by default, requiring explicit `?` annotation for nullable types (e.g., `string?`). The compiler performs static analysis to warn about potential null reference exceptions, encouraging defensive programming and catching null-related bugs at compile time. Enable NRT with `<Nullable>enable</Nullable>` in project file, and use null-forgiving operator `!` when you're certain a value isn't null despite compiler warnings.

30. Do switch expressions have any return type limitations?

**Answer:** Switch expressions must return a consistent type across all branches, meaning all `case` expressions must be compatible with the expression's return type. If branches return different types, they must share a common base type or be implicitly convertible, or you must explicitly convert them. Switch expressions are expressions (not statements), so they must produce a value, unlike traditional switch statements which can have void branches and side effects.

31. What is yield return used for?

**Answer:** `yield return` creates iterator methods that return `IEnumerable<T>` or `IEnumerator<T>`, enabling lazy evaluation where values are generated on-demand as they're enumerated. It allows writing methods that appear to return collections but actually generate items one at a time, reducing memory usage for large sequences. Use `yield return` for creating custom iterators, processing large datasets without loading everything into memory, or implementing generator patterns where values are computed lazily.

32. How many generations does the Garbage Collector have?

**Answer:** The .NET Garbage Collector has three generations: Generation 0 (youngest, short-lived objects), Generation 1 (intermediate, survived one collection), and Generation 2 (oldest, long-lived objects). Objects start in Gen 0, and surviving objects are promoted to higher generations, with Gen 2 collections being the most expensive. The GC also has a Large Object Heap (LOH) for objects >= 85KB, which is collected with Gen 2 but uses a different algorithm due to the cost of moving large objects.

33. What is Interlocked class user for?

**Answer:** `Interlocked` provides atomic operations for simple variables (increment, decrement, exchange, compare-and-swap) without explicit locking, using CPU-level atomic instructions. It's used for thread-safe operations on shared variables like counters or flags, providing better performance than locks for simple operations. Use `Interlocked` for atomic integer operations, reference swapping, or when you need lock-free synchronization for simple scenarios, though it's limited to basic operations compared to more complex synchronization primitives.

34. What is the code generated by compiler for auto properties?

**Answer:** Auto properties generate a private backing field and public getter/setter methods behind the scenes, with the compiler automatically creating the field name (typically `<PropertyName>k__BackingField`). For `{ get; set; }`, both getter and setter are generated, while `{ get; init; }` creates an init-only setter, and `{ get; private set; }` creates a private setter. The generated IL is equivalent to manually written properties with backing fields, just more concise in source code.

35. How is Polymorphism implemented in C# ?

**Answer:** Polymorphism in C# is implemented through virtual methods and method overriding, where base classes define `virtual` methods that derived classes can `override` with their own implementations. The runtime uses virtual method tables (vtables) to resolve the correct method implementation based on the actual object type, not the reference type. Interfaces also enable polymorphism through multiple interface implementation, allowing objects to be treated as different types based on implemented interfaces, with the compiler and runtime resolving the correct interface method implementations.

36. How is Encapsulation implemented in C# ?

**Answer:** Encapsulation is implemented through access modifiers (`private`, `protected`, `internal`, `public`) that control visibility of class members, hiding implementation details while exposing public interfaces. Properties provide controlled access to private fields through getters/setters, allowing validation and logic while maintaining a clean API. Classes encapsulate related data and behavior together, with private members hidden from external code and public members defining the class's contract, enabling information hiding and abstraction.

37. What is the difference between ref and out parameters?

**Answer:** `ref` parameters must be initialized before passing to the method and can be read/written by the method, while `out` parameters don't need initialization and the method must assign them before returning. `ref` passes a reference to an existing variable, while `out` is for returning values from methods, with the compiler ensuring `out` parameters are assigned. Use `ref` when you need to modify an existing variable, and `out` when you need to return multiple values or when the parameter represents output rather than input.

38. How does the using statement work ?

**Answer:** The `using` statement ensures `Dispose()` is called on `IDisposable` objects, even if an exception occurs, by translating to a try-finally block that calls `Dispose()`. `using (var resource = new Resource()) { }` automatically disposes `resource` when leaving the block, preventing resource leaks. For async code, use `await using` which works with `IAsyncDisposable` and calls `DisposeAsync()`, ensuring proper cleanup of async resources like database connections or file streams.

39. What is delegate and how is it used?

**Answer:** A delegate is a type-safe function pointer that references methods with a specific signature, allowing methods to be passed as parameters, stored in variables, or invoked dynamically. Delegates enable callback patterns, event handling, and functional programming constructs in C#, with built-in delegates like `Action<T>` and `Func<T, TResult>` for common scenarios. Use delegates for event handling, callback mechanisms, or when you need to decouple method invocation from method definition, with lambda expressions providing concise delegate creation syntax.

40. Explain method overloading and overriding

**Answer:** Method overloading defines multiple methods with the same name but different parameters (different types, counts, or parameter modifiers), resolved at compile time based on arguments. Method overriding redefines a `virtual` or `abstract` method in a derived class using the `override` keyword, resolved at runtime based on the actual object type. Overloading provides multiple ways to call similar functionality, while overriding customizes inherited behavior, with overloading being a compile-time feature and overriding being a runtime polymorphic feature.

41. Difference between IEnumerable and IQueryable

**Answer:** `IEnumerable<T>` represents in-memory collections and executes LINQ operations in C# using delegates, while `IQueryable<T>` represents queries against external data sources and executes operations via expression trees that are translated to the underlying query language (e.g., SQL). `IEnumerable` operations execute immediately when enumerated, while `IQueryable` defers execution until enumeration, allowing query providers to optimize and translate queries. Use `IEnumerable` for in-memory collections, and `IQueryable` for database queries or other queryable data sources where you want the provider to optimize the query.

42. What are expression trees in LINQ?

**Answer:** Expression trees are data structures that represent code as data, allowing code to be analyzed, transformed, and translated at runtime rather than compiled to IL. In LINQ, `IQueryable` uses expression trees to represent queries, which EF Core and other providers translate to SQL or other query languages. Expression trees enable deferred query execution, query optimization, and dynamic query building, as they can be inspected and modified before execution, unlike compiled delegates.

43. How does exception handling work in C#?

**Answer:** Exception handling uses `try-catch-finally` blocks where `try` contains code that might throw exceptions, `catch` handles specific exception types, and `finally` executes cleanup code regardless of exceptions. Exceptions propagate up the call stack until caught, and you can catch specific types (`catch (ArgumentException ex)`) or general exceptions (`catch (Exception ex)`). Use `throw` to rethrow exceptions or throw new ones, with `finally` blocks ensuring resource cleanup even when exceptions occur, though `using` statements are preferred for `IDisposable` resources.

44. Name all the ways to rethrow an exception

**Answer:** Use `throw;` to rethrow the original exception preserving the stack trace, `throw ex;` to rethrow but reset the stack trace (loses original call site), or `throw new Exception("message", ex);` to wrap in a new exception while preserving the inner exception. `throw;` is preferred as it maintains the original exception context, while wrapping is useful when you need to add context or transform exception types, with the inner exception preserving the original error information.

45. Explain the generics

**Answer:** Generics allow you to define type parameters in classes, methods, and interfaces, enabling code reuse with type safety without casting or boxing overhead. Generic types like `List<T>` or `Dictionary<TKey, TValue>` are defined once but work with any type, with the compiler generating specific implementations for each used type parameter. Generics provide compile-time type checking, better performance than non-generic alternatives, and enable patterns like repositories (`IRepository<T>`) that work with any entity type while maintaining type safety.

46. What is the difference between Auto and Manual reset events?

**Answer:** `AutoResetEvent` automatically resets to non-signaled state after a single waiting thread is released, allowing one thread through per signal, while `ManualResetEvent` stays signaled until manually reset, allowing multiple threads through. Use `AutoResetEvent` for one-to-one thread signaling (producer-consumer with one consumer), and `ManualResetEvent` for one-to-many signaling (notifying multiple waiting threads simultaneously). Both are legacy synchronization primitives; prefer `SemaphoreSlim` or other modern alternatives for new code, as they're more flexible and async-compatible.

47. What are Channels in C#?

**Answer:** Channels (`System.Threading.Channels`) provide a thread-safe producer-consumer pattern for passing data between async operations, with `ChannelWriter<T>` for producing and `ChannelReader<T>` for consuming. They support bounded and unbounded queues, backpressure handling, and efficient async/await patterns without blocking threads. Channels are ideal for implementing pipelines, message queues, or any scenario where you need to pass data between concurrent async operations, providing better performance and simpler code than traditional producer-consumer patterns.

48. Difference between volatile and Interlocked

**Answer:** `volatile` ensures that reads/writes to a field aren't cached in CPU registers and are always read from memory, providing visibility guarantees but not atomicity for compound operations. `Interlocked` provides atomic operations (increment, exchange, compare-and-swap) that are both thread-safe and atomic, preventing race conditions for simple operations. Use `volatile` for simple flags or fields where you only need visibility, and `Interlocked` when you need atomic read-modify-write operations, as `volatile` doesn't prevent race conditions for operations like `counter++`.

49. Explain how Async Streams work

**Answer:** Async streams (`IAsyncEnumerable<T>`) combine async/await with iterators, allowing you to `yield return` in async methods and `await foreach` to consume items as they're produced asynchronously. They enable streaming large datasets without loading everything into memory, with each `await foreach` iteration awaiting the next item's production. Use async streams for I/O-bound sequences (database queries, file reading, API pagination) where items arrive over time, providing efficient memory usage and responsive user experiences for large or slow data sources.

50. Difference between Task(.)Run and TaskFactory(.).StartNew

**Answer:** `Task.Run()` is a simplified API that uses the default task scheduler and is optimized for common scenarios, automatically unwrapping nested tasks and using `TaskCreationOptions.DenyChildAttach`. `TaskFactory.StartNew()` provides more control over task creation (custom scheduler, task creation options, cancellation tokens) but requires more parameters and can have subtle behavior differences. Prefer `Task.Run()` for most scenarios as it's simpler and handles common cases correctly, using `TaskFactory.StartNew()` only when you need specific scheduling behavior or advanced options.

by Anton Martyniuk antondevtips.com
