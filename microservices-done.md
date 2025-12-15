# Microservices Architecture Interview Questions & Answers

## Core Concepts & Principles

### 1. What are microservices and how do they differ from monolithic architecture?
**Answer:**
**Microservices**: Architectural style where application is collection of small, independent services. Each service runs own process, communicates via APIs.

**Monolithic**: Single unified application with all components tightly coupled.

**Differences**: Microservices offer independent deployment, technology diversity, fault isolation. Monoliths simpler to develop initially but harder to scale.

---

### 2. What are the main characteristics of microservices?
**Answer:**
1. **Single responsibility**: Each service focuses on one business capability
2. **Independently deployable**: Deploy without affecting other services
3. **Decentralized data**: Each service owns its data
4. **Technology agnostic**: Different tech stacks per service
5. **Autonomous**: Teams own services end-to-end

---

### 3. What is Domain-Driven Design (DDD) and bounded contexts?
**Answer:**
**DDD**: Approach to software development focusing on core domain logic and domain models.

**Bounded Context**: Explicit boundary within which domain model is defined. Each microservice typically represents one bounded context.

**Benefits**: Clear service boundaries, reduced coupling, aligned with business domains.

---

### 4. What is the Single Responsibility Principle in microservices?
**Answer:**
**SRP**: Each microservice should have one reason to change - handle one business capability.

**Example**: Order Service handles orders only, not payments or inventory.

**Benefits**: Easier maintenance, clear ownership, independent scaling.

---

### 5. Explain the advantages and disadvantages of microservices
**Answer:**
**Advantages**:
- Independent deployment and scaling
- Technology flexibility
- Fault isolation
- Team autonomy

**Disadvantages**:
- Increased complexity (distributed systems)
- Network latency
- Data consistency challenges
- More operational overhead

---

## Communication Patterns

### 6. What are synchronous vs asynchronous communication patterns?
**Answer:**
**Synchronous** (REST, gRPC): Client waits for response. Simple but creates tight coupling.

**Asynchronous** (Message queues, events): Fire-and-forget. Better decoupling, resilience.

**Use sync** for queries, **async** for commands and events.

---

### 7. What is REST and when should you use it?
**Answer:**
**REST**: HTTP-based communication using standard methods (GET, POST, PUT, DELETE).

**When to use**: Request/response patterns, CRUD operations, public APIs.

**Pros**: Simple, widely supported, stateless.
**Cons**: Chattiness, over-fetching, coupling.

---

### 8. What is gRPC and its advantages over REST?
**Answer:**
**gRPC**: High-performance RPC framework using Protocol Buffers (binary serialization).

**Advantages**:
- 7-10x faster than JSON/REST
- Strong typing with protobuf
- Bi-directional streaming
- Built-in code generation

**Use for**: Internal service-to-service communication, high-throughput scenarios.

---

### 9. What is message-based communication and message queues?
**Answer:**
**Message queues**: Asynchronous communication via intermediate broker (RabbitMQ, Kafka, Azure Service Bus).

**Pattern**: Producer sends messages to queue, consumer processes independently.

**Benefits**: Decoupling, reliability, load leveling, asynchronous processing.

---

### 10. What is the difference between message queues and event streams?
**Answer:**
**Message Queue** (RabbitMQ, SQS): Point-to-point or pub/sub. Messages deleted after consumption.

**Event Stream** (Kafka, Event Hubs): Append-only log. Events retained, multiple consumers can replay.

**Use queues** for commands, **streams** for events and event sourcing.

---

## API Gateway & Service Mesh

### 11. What is an API Gateway and why use it?
**Answer:**
**API Gateway**: Single entry point for client requests. Routes to appropriate microservices.

**Responsibilities**:
- Request routing
- Authentication/authorization
- Rate limiting
- Request/response transformation
- Load balancing

**Tools**: Kong, NGINX, AWS API Gateway, Azure API Management.

---

### 12. What is the Backend for Frontend (BFF) pattern?
**Answer:**
**BFF**: Separate API gateway per client type (web, mobile, IoT).

**Benefits**: Optimized responses per client, reduces over-fetching, client-specific logic.

**Example**: Mobile BFF returns minimal data, web BFF returns rich data.

---

### 13. What is a Service Mesh?
**Answer:**
**Service Mesh**: Infrastructure layer handling service-to-service communication.

**Features**:
- Service discovery
- Load balancing
- Encryption (mTLS)
- Observability
- Circuit breaking
- Retry logic

**Tools**: Istio, Linkerd, Consul.

---

### 14. Difference between API Gateway and Service Mesh?
**Answer:**
**API Gateway**: North-south traffic (client to services). Single entry point.

**Service Mesh**: East-west traffic (service to service). Distributed proxies.

**Use both**: Gateway for external, mesh for internal communication.

---

## Data Management

### 15. What is the Database per Service pattern?
**Answer:**
**Pattern**: Each microservice owns its database. No direct database sharing between services.

**Benefits**: Service independence, polyglot persistence, schema evolution.

**Challenges**: Data consistency, transactions, queries across services.

---

### 16. What is polyglot persistence?
**Answer:**
**Polyglot persistence**: Different services use different database types based on needs.

**Examples**:
- SQL for transactional data
- NoSQL for high-volume reads
- Graph DB for relationships
- Time-series DB for metrics

---

### 17. How to handle distributed transactions in microservices?
**Answer:**
**Avoid 2PC**: Two-phase commit doesn't scale in distributed systems.

**Solutions**:
1. **Saga pattern**: Sequence of local transactions with compensation
2. **Event sourcing**: Store events, rebuild state
3. **Eventual consistency**: Accept temporary inconsistency

---

### 18. What is the Saga pattern?
**Answer:**
**Saga**: Sequence of local transactions. Each publishes event triggering next step.

**Types**:
- **Choreography**: Services react to events independently
- **Orchestration**: Central coordinator manages workflow

**Compensation**: Rollback via compensating transactions if step fails.

---

### 19. What is Event Sourcing?
**Answer:**
**Event Sourcing**: Store all changes as sequence of events instead of current state.

**Benefits**: Complete audit trail, temporal queries, event replay, CQRS enablement.

**Challenges**: Event schema evolution, increased storage, eventual consistency.

---

### 20. What is CQRS (Command Query Responsibility Segregation)?
**Answer:**
**CQRS**: Separate models for reads (queries) and writes (commands).

**Benefits**: Optimized read/write models, scalability, event sourcing support.

**Pattern**: Commands update write DB, events populate read DB (projections).

---

## Resilience & Fault Tolerance

### 21. What is the Circuit Breaker pattern?
**Answer:**
**Circuit Breaker**: Prevents cascading failures by stopping calls to failing service.

**States**:
- **Closed**: Normal operation
- **Open**: Failing, reject requests immediately
- **Half-Open**: Test if service recovered

**Libraries**: Polly (.NET), Resilience4j (Java), Hystrix (deprecated).

---

### 22. What is the Retry pattern and when to use it?
**Answer:**
**Retry**: Automatically retry failed requests with exponential backoff.

**When to use**: Transient failures (network glitches, temporary unavailability).

**Don't retry**: Non-idempotent operations without idempotency keys, validation errors.

**Pattern**: Exponential backoff with jitter to avoid thundering herd.

---

### 23. What is the Bulkhead pattern?
**Answer:**
**Bulkhead**: Isolate resources (thread pools, connections) per service to prevent resource exhaustion.

**Analogy**: Ship bulkheads prevent entire ship sinking if one compartment floods.

**Implementation**: Separate connection pools, thread pools per service dependency.

---

### 24. What is the Timeout pattern?
**Answer:**
**Timeout**: Set maximum wait time for service response. Fail fast if exceeded.

**Benefits**: Prevents indefinite blocking, frees resources, improves responsiveness.

**Best practice**: Set realistic timeouts based on SLA, combine with retry and circuit breaker.

---

### 25. What is graceful degradation?
**Answer:**
**Graceful degradation**: Provide reduced functionality when dependencies fail instead of complete failure.

**Example**: Show cached product data if inventory service down, disable recommendations if ML service fails.

**Pattern**: Fallback to defaults, cached data, or reduced features.

---

## Service Discovery & Configuration

### 26. What is Service Discovery?
**Answer:**
**Service Discovery**: Automatically detect service instances and their locations.

**Types**:
- **Client-side** (Eureka, Consul): Client queries registry
- **Server-side** (Kubernetes, AWS ELB): Load balancer queries registry

**Benefits**: Dynamic scaling, automatic failover, no hardcoded endpoints.

---

### 27. What is health check and liveness/readiness probes?
**Answer:**
**Health check**: Endpoint reporting service health status.

**Liveness**: Is service alive? Restart if fails.

**Readiness**: Is service ready for traffic? Remove from load balancer if fails.

**Kubernetes**: `/health/live` and `/health/ready` endpoints.

---

### 28. What is externalized configuration?
**Answer:**
**Externalized config**: Store configuration outside code (environment variables, config servers).

**Tools**: Spring Cloud Config, Consul, Azure App Configuration, AWS Parameter Store.

**Benefits**: Same artifact across environments, runtime config updates, secrets management.

---

### 29. What is the difference between configuration and secrets?
**Answer:**
**Configuration**: Non-sensitive settings (URLs, feature flags, timeouts).

**Secrets**: Sensitive data (passwords, API keys, certificates).

**Storage**: Config in plain text, secrets encrypted at rest. Use HashiCorp Vault, Azure Key Vault, AWS Secrets Manager for secrets.

---

## Observability & Monitoring

### 30. What are the three pillars of observability?
**Answer:**
1. **Logs**: Detailed event records per service
2. **Metrics**: Aggregated measurements (latency, throughput, errors)
3. **Traces**: Request flow across services

**Tools**: ELK/EFK (logs), Prometheus (metrics), Jaeger/Zipkin (traces).

---

### 31. What is distributed tracing?
**Answer:**
**Distributed tracing**: Track request flow across multiple services with correlation IDs.

**Components**:
- **Trace**: End-to-end request journey
- **Span**: Single operation within trace
- **Correlation ID**: Unique ID propagated through call chain

**Tools**: Jaeger, Zipkin, AWS X-Ray, Azure Application Insights.

---

### 32. What is structured logging and correlation IDs?
**Answer:**
**Structured logging**: JSON format with key-value pairs for machine parsing.

**Correlation ID**: Unique ID for request, propagated across services. Enables trace aggregation.

**Pattern**: Generate at gateway, include in all logs and downstream calls.

---

### 33. What metrics should you monitor in microservices?
**Answer:**
**RED metrics**:
- **Rate**: Requests per second
- **Errors**: Error rate
- **Duration**: Latency/response time

**Additional**: CPU, memory, database connections, queue depth, circuit breaker state.

**Tools**: Prometheus + Grafana, Datadog, New Relic.

---

### 34. What is the difference between monitoring and observability?
**Answer:**
**Monitoring**: Predefined metrics and alerts for known failure modes.

**Observability**: Ability to understand system state from outputs. Debug unknown issues.

**Observability** enables asking new questions without deploying code. Monitoring tracks known problems.

---

## Security

### 35. How to implement authentication in microservices?
**Answer:**
**API Gateway**: Authenticate at gateway, propagate user context to services.

**Token-based**: JWT tokens with user claims. Services validate tokens.

**Service-to-service**: mTLS (mutual TLS) or OAuth2 client credentials.

**Pattern**: Gateway handles external auth, internal services trust propagated identity.

---

### 36. What is OAuth2 and how does it work with microservices?
**Answer:**
**OAuth2**: Authorization framework for delegated access.

**Flow**: Client → Auth Server (get token) → API Gateway → Services (validate token).

**Token types**: Access tokens (short-lived), refresh tokens (long-lived).

**Use for**: User authorization, third-party API access.

---

### 37. What is zero trust security model?
**Answer:**
**Zero trust**: Never trust, always verify. All service-to-service calls authenticated.

**Implementation**: mTLS between services, no implicit trust within network.

**Tools**: Service mesh (Istio) provides automatic mTLS, certificate rotation.

---

### 38. How to handle secrets in microservices?
**Answer:**
**Never hardcode**: Use secret management systems.

**Solutions**: HashiCorp Vault, Azure Key Vault, AWS Secrets Manager, Kubernetes Secrets.

**Best practices**: Rotate secrets regularly, encrypt at rest, use managed identities when possible.

---

## Deployment & DevOps

### 39. What is containerization and why use it for microservices?
**Answer:**
**Containerization** (Docker): Package service with dependencies into portable container.

**Benefits**: Consistent environments, fast startup, resource isolation, easy scaling.

**Pattern**: One service per container, immutable deployments.

---

### 40. What is container orchestration?
**Answer:**
**Orchestration** (Kubernetes, ECS, Docker Swarm): Automate container deployment, scaling, networking.

**Features**: Self-healing, auto-scaling, load balancing, rolling updates, service discovery.

**Kubernetes**: Industry standard. Pods, Services, Deployments, ConfigMaps.

---

### 41. What is blue-green deployment?
**Answer:**
**Blue-green**: Two identical environments. Deploy to green, test, switch traffic from blue.

**Benefits**: Zero downtime, instant rollback.

**Challenge**: Cost (duplicate infrastructure), database migrations.

---

### 42. What is canary deployment?
**Answer:**
**Canary**: Gradually roll out to small subset of users, monitor, expand if healthy.

**Pattern**: 5% → 25% → 50% → 100% with monitoring at each stage.

**Benefits**: Risk mitigation, early issue detection, gradual rollout.

---

### 43. What is CI/CD in microservices?
**Answer:**
**CI/CD**: Continuous Integration/Continuous Deployment. Automate build, test, deploy.

**Per service**: Independent pipelines per microservice.

**Pipeline**: Code → Build → Unit tests → Integration tests → Deploy to staging → Deploy to production.

**Tools**: Jenkins, GitLab CI, GitHub Actions, Azure DevOps.

---

### 44. What is infrastructure as code (IaC)?
**Answer:**
**IaC**: Define infrastructure using code (Terraform, CloudFormation, ARM templates).

**Benefits**: Version control, reproducibility, automation, disaster recovery.

**Pattern**: Store IaC in git alongside application code.

---

## Design Patterns

### 45. What is the Strangler Fig pattern?
**Answer:**
**Strangler Fig**: Gradually migrate from monolith to microservices by replacing functionality piece by piece.

**Pattern**: Route new features to microservices, incrementally migrate existing features.

**Benefits**: Low risk, continuous delivery during migration.

---

### 46. What is the Anti-Corruption Layer?
**Answer:**
**ACL**: Translation layer preventing legacy system concepts from polluting new microservices.

**Use case**: Interfacing with legacy monoliths or external systems with different models.

**Implementation**: Adapter/Facade pattern translating between domain models.

---

### 47. What is the Sidecar pattern?
**Answer:**
**Sidecar**: Deploy helper container alongside main service container in same pod.

**Use cases**: Logging, monitoring, service mesh proxy, configuration.

**Example**: Envoy proxy as sidecar for Istio service mesh.

---

### 48. What is the Ambassador pattern?
**Answer:**
**Ambassador**: Proxy for outgoing connections, handling cross-cutting concerns.

**Responsibilities**: Connection pooling, retry logic, circuit breaking, monitoring.

**Difference from sidecar**: Ambassador focuses on outbound traffic.

---

### 49. What is the Backends for Frontends (BFF) pattern?
**Answer:**
**BFF**: Create separate backend API for each frontend type.

**Example**: Mobile BFF (lightweight), Web BFF (rich data), IoT BFF (minimal).

**Benefits**: Optimized for client needs, reduces coupling, independent evolution.

---

### 50. What is event-driven architecture?
**Answer:**
**Event-driven**: Services communicate via events published to message broker.

**Pattern**: Service publishes event when state changes, other services subscribe and react.

**Benefits**: Loose coupling, scalability, audit trail.

**Tools**: Kafka, RabbitMQ, Azure Event Hubs, AWS EventBridge.

---

## Testing & Quality

### 51. What is the testing pyramid for microservices?
**Answer:**
**Layers** (bottom to top):
1. **Unit tests**: Test service logic in isolation (70%)
2. **Integration tests**: Test service with dependencies (20%)
3. **Contract tests**: Verify API contracts (Consumer-driven)
4. **E2E tests**: Full system tests (10%)

**Minimize E2E**: Slow, flaky, expensive.

---

### 52. What is contract testing?
**Answer:**
**Contract testing**: Verify service honors API contract expected by consumers.

**Tools**: Pact, Spring Cloud Contract.

**Pattern**: Consumer defines expectations, provider verifies it meets them.

**Benefits**: Prevents breaking changes, enables independent deployment.

---

### 53. What is chaos engineering?
**Answer:**
**Chaos engineering**: Deliberately inject failures to test system resilience.

**Practices**: Kill random instances, inject latency, partition networks.

**Tools**: Chaos Monkey, Gremlin, LitmusChaos.

**Goal**: Find weaknesses before they cause outages.

---

## Performance & Scalability

### 54. What is horizontal vs vertical scaling?
**Answer:**
**Horizontal** (scale out): Add more service instances. Preferred for microservices.

**Vertical** (scale up): Increase resources per instance. Limited by hardware.

**Microservices**: Enable independent horizontal scaling per service based on load.

---

### 55. What is auto-scaling and how does it work?
**Answer:**
**Auto-scaling**: Automatically adjust instance count based on metrics (CPU, memory, request rate).

**Types**:
- **Horizontal Pod Autoscaler** (Kubernetes): Scale pods
- **Cluster Autoscaler**: Scale nodes
- **Cloud autoscaling**: AWS ASG, Azure VMSS

**Metrics**: CPU > 70% → scale up, CPU < 30% → scale down.

---

### 56. What is caching strategy in microservices?
**Answer:**
**Levels**:
1. **Client-side**: Cache in API gateway
2. **Service-level**: In-memory cache per service
3. **Distributed**: Redis, Memcached shared across instances

**Patterns**: Cache-aside, write-through, read-through.

**Invalidation**: TTL, event-based, cache tags.

---

### 57. What is the difference between stateless and stateful services?
**Answer:**
**Stateless**: No local state. Any instance handles any request. Scales easily.

**Stateful**: Maintains state (sessions, connections). Requires sticky sessions or state externalization.

**Best practice**: Design stateless services. Externalize state to Redis, databases.

---

### 58. What is asynchronous communication and eventual consistency?
**Answer:**
**Async communication**: Fire-and-forget via messages/events. No immediate response.

**Eventual consistency**: Data eventually becomes consistent across services. Temporary inconsistency accepted.

**Trade-off**: Sacrifice immediate consistency for scalability and availability (CAP theorem).

---

## Migration & Modernization

### 59. How to migrate from monolith to microservices?
**Answer:**
**Strategy**:
1. **Identify bounded contexts**: Domain-driven design
2. **Strangler Fig pattern**: Incrementally extract services
3. **Start with edges**: Extract non-critical functionality first
4. **Extract hotspots**: Move high-change areas
5. **Anti-corruption layer**: Protect new services from legacy

**Don't**: Big bang rewrite. Migrate incrementally.

---

### 60. What are common microservices anti-patterns?
**Answer:**
1. **Distributed monolith**: Tightly coupled services, shared database
2. **Nano-services**: Too granular, excessive network overhead
3. **Shared database**: Breaks service independence
4. **Synchronous coupling**: Cascading failures
5. **Lack of automation**: Manual deployment, testing
6. **Ignoring network failures**: Assuming reliable network

**Avoid**: Microservices for the sake of it. Understand trade-offs.

---
