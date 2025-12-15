# Next.js Interview Questions - Refined Edition

## Core Concepts

### 1. Explain how routing works in Next.js (App Router vs Pages Router)
**Answer:**
**App Router** (Next.js 13+): Uses `app/` directory with file-system routing. Folders define routes, `page.tsx` renders UI. Supports layouts, Server Components, streaming, and modern features.

**Pages Router**: Uses `pages/` directory. Each file becomes a route. Traditional React patterns with API routes.

App Router is recommended for new projects with better performance and modern features. Pages Router is suitable for existing apps or simpler migration paths.

---

### 2. What are Server Components and Client Components?
**Answer:**
**Server Components** (default):
- Render on server, send HTML to client
- Can directly access databases/APIs
- No JavaScript sent for component logic
- Cannot use hooks or browser APIs

**Client Components** (use `'use client'`):
- Run in browser
- Support hooks, interactivity, browser APIs
- Full React features

**Best practice:** Use Server Components by default. Only use Client Components when you need interactivity.

---

### 3. What is the difference between Server Components, Client Components, and Server Actions?
**Answer:**
- **Server Components**: Render on server, send HTML
- **Client Components**: Render in browser, support interactivity
- **Server Actions**: Server-side functions called from Client Components for mutations

Use Server Components for rendering, Client Components for interactivity, Server Actions for form submissions and mutations.

---

### 4. Explain how data fetching works in App Router
**Answer:** Server Components can be async functions that directly `await fetch()` or database queries. Next.js automatically:
- Deduplicates identical requests
- Caches responses
- Handles revalidation

Extended `fetch` API supports caching options: `cache: 'force-cache'`, `revalidate`, `tags` for fine-grained control.

No need for separate data fetching hooks - just await in Server Components.

---

### 5. What is the difference between SSG, SSR, and ISR?
**Answer:**
**Static Generation (SSG):**
- Pre-renders at build time
- Fastest load times, best SEO
- Use for static content

**Server-Side Rendering (SSR):**
- Renders on each request
- Fresh data, slower response
- Use for dynamic, per-request content

**Incremental Static Regeneration (ISR):**
- Pre-renders at build time
- Regenerates in background after specified time
- Combines SSG and SSR benefits
- Use for content that changes periodically

---

### 6. How to use Server Actions?
**Answer:** Create async functions with `'use server'` directive, call them from Client Components like regular functions.

**Features:**
- Receive `FormData` or serializable arguments
- Perform server operations (DB mutations, API calls)
- Return results automatically serialized
- Type-safe, no API route boilerplate

Use for form submissions, mutations, or any server-side operations.

---

### 7. What are Server Actions vs API Routes?
**Answer:**
**Server Actions:**
- Server functions called directly from Client Components
- Type-safe, no HTTP overhead
- Simpler for internal mutations
- Automatic serialization

**API Routes (Route Handlers):**
- HTTP endpoints accessible from anywhere
- REST API for external clients
- Standard HTTP methods

Use Server Actions for internal mutations, API routes for external access or REST APIs.

---

## Architecture & Design

### 8. How to structure a Next.js application?
**Answer:** Feature-based organization:

```
app/                   (Routes)
├── (auth)/           (Route group - no URL impact)
│   ├── login/
│   └── register/
├── dashboard/
└── layout.tsx

components/           (Reusable components)
lib/                  (Utilities, helpers)
actions/             (Server Actions)
types/               (TypeScript types)
```

**Principles:**
- Group related features
- Use route groups for organization
- Keep Server Actions with related features
- Shared components in `/components`

---

### 9. What is the difference between layout.tsx and page.tsx?
**Answer:**
**layout.tsx:**
- Shared UI wrapping child routes
- Persists across navigation
- Maintains state during navigation
- Can be nested for hierarchical UI

**page.tsx:**
- Route-specific UI
- Changes with navigation
- Defines the actual route

Layouts enable shared headers/navigation, pages represent specific routes.

---

### 10. What are dynamic routes and catch-all routes?
**Answer:**
**Dynamic routes** (`[id]`):
- Match single segment
- Access via `params.id`

**Catch-all routes** (`[...slug]`):
- Match multiple segments
- Access via `params.slug` (array)

**Optional catch-all** (`[[...slug]]`):
- Match route with or without segments

Use dynamic for single parameters, catch-all for flexible paths.

---

### 11. What are loading.tsx and error.tsx files?
**Answer:**
**loading.tsx:**
- Loading UI while route segments load
- Instant feedback during data fetching
- Automatic loading states

**error.tsx:**
- Error boundaries for route segments
- Catch errors, display fallback UI
- Enable error recovery
- Isolate errors to specific segments

Both improve UX through proper loading and error states.

---

### 12. What are parallel routes and intercepting routes?
**Answer:**
**Parallel routes** (`@folder`):
- Simultaneous rendering of multiple pages in same layout
- Conditional layouts based on state
- Use for dashboards with multiple views

**Intercepting routes** (`(.)folder`):
- Intercept navigation to show routes in modals/overlays
- Maintain URL structure
- Modal patterns without losing context

Advanced routing patterns for complex UIs.

---

### 13. How to implement API versioning?
**Answer:**
**Options:**
1. **Path-based**: `/api/v2/users`
2. **Header-based**: `X-API-Version: v2`
3. **Route groups**: Organize versions in folders

Use route structure for versioning, maintain backward compatibility, and migrate gradually.

---

## Data Fetching & State

### 14. Name 3 ways to fetch data in Next.js
**Answer:**
1. **Async Server Components**: Direct `fetch()` or database queries with automatic deduplication
2. **Route Handlers**: REST endpoints for external clients
3. **Server Actions**: For mutations and form submissions

Each serves different use cases - rendering, external APIs, or mutations.

---

### 15. How does caching work in Next.js?
**Answer:** Three cache layers:

**1. Fetch Cache:**
- Stores `fetch()` responses
- Configure with `cache`, `revalidate`, `tags`

**2. Router Cache:**
- Client-side route segment cache
- Instant navigation

**3. Full Route Cache:**
- Complete rendered pages for static routes

Configure through fetch options, understand behavior, use revalidation for invalidation.

---

### 16. What is revalidation (time-based and on-demand)?
**Answer:**
**Time-based** (`revalidate: 3600`):
- Regenerate after specified time
- Good for periodic updates
- ISR pattern

**On-demand** (`revalidatePath`, `revalidateTag`):
- Immediate invalidation
- Trigger after mutations
- Fresh content instantly

Use time-based for periodic updates, on-demand after data changes.

---

### 17. How to invalidate cache with revalidatePath and revalidateTag?
**Answer:**
**revalidatePath('/path'):**
- Invalidate specific route cache
- Use after mutations affecting specific routes

**revalidateTag('tag'):**
- Invalidate all routes with matching tag
- Group related data for efficient invalidation

Call from Server Actions or Route Handlers after data mutations.

---

### 18. How does Request Memoization work?
**Answer:** Next.js automatically deduplicates identical `fetch` requests within the same render pass.

**Benefits:**
- Prevents duplicate API calls
- Caches results during render
- Improves performance
- Works automatically

Multiple components can fetch same data without multiple requests.

---

### 19. Name ways to manage state in Next.js
**Answer:**
**By scope:**
- **Server state**: Server Components (data fetching)
- **Local state**: `useState` in Client Components
- **URL state**: Search params (shareable)
- **Persistent state**: Cookies/headers
- **Complex client state**: Zustand, Redux

**Recommendation:** Prefer Server Components for data, minimize client state.

---

### 20. What is the difference between Zustand, Redux, and React Context?
**Answer:**
**Context:**
- Built-in, no dependencies
- Simple state sharing
- Can cause re-render issues

**Zustand:**
- Minimal boilerplate
- Simple API
- Good for moderate complexity

**Redux:**
- Powerful, comprehensive
- Middleware ecosystem
- DevTools support
- Complex setup

**For Next.js:** Server Components reduce need for client state management.

---

## Security & Authentication

### 21. How to add authentication to Next.js?
**Answer:**
**Options:**
1. **NextAuth.js (Auth.js)**: Comprehensive auth solution with OAuth, credentials, JWT
2. **Custom**: Middleware + cookies/JWT + Server Actions

**Implementation:**
- Use middleware for route protection
- Store sessions in httpOnly cookies
- Implement authentication providers
- Protect routes at middleware level

NextAuth.js recommended for production-ready authentication.

---

### 22. How to protect routes with middleware?
**Answer:** Create `middleware.ts` in project root:

**Capabilities:**
- Runs before request completes
- Check authentication tokens
- Redirect unauthorized users
- Edge runtime (fast performance)

Use `NextResponse.redirect()` for unauthorized access, check cookies/headers for auth tokens.

---

### 23. How would you implement Login functionality?
**Answer:**
1. Create login form (Client Component)
2. Call Server Action with credentials
3. Validate credentials server-side
4. Store session in httpOnly cookie
5. Redirect to protected route

**Security:**
- Server-side validation only
- Hash passwords (bcrypt)
- Never log passwords
- Use secure session management

---

### 24. How to implement role-based access control (RBAC)?
**Answer:**
**Approach:**
1. Store roles in JWT or session
2. Check roles in middleware (route-level protection)
3. Check roles in Server Components (component-level)
4. Backend validation as source of truth

**Implementation:**
- Decode roles from JWT/session
- Compare required vs user roles
- Deny access with proper error messages
- Validate on server, never trust client

---

### 25. How to handle sensitive data securely?
**Answer:**
**Never:**
- Store secrets in `NEXT_PUBLIC_` variables
- Expose sensitive data in Client Components
- Log passwords, tokens, or PII
- Trust client-side validation
- Hardcode secrets

**Always:**
- Keep secrets in Server Components/Actions only
- Use httpOnly cookies for tokens
- Use HTTPS in production
- Implement CSP headers
- Sanitize user inputs
- Validate on server

---

## Performance & Optimization

### 26. How to optimize bundle size?
**Answer:**
1. **Use Server Components**: Reduce client JavaScript
2. **Dynamic imports**: `next/dynamic` for code splitting
3. **Tree shaking**: Production builds remove unused code
4. **Analyze bundles**: `@next/bundle-analyzer`
5. **Import wisely**: Only needed modules

Monitor bundle size, use code splitting, leverage Server Components.

---

### 27. What is code splitting and lazy loading?
**Answer:**
**Code splitting:**
- Divide JavaScript into chunks
- Load on-demand
- Reduce initial bundle

**Lazy loading:**
- Load components/routes when needed
- Improve initial load time

Next.js automatically code-splits routes. Use dynamic imports for manual splitting.

---

### 28. How does image optimization work with next/image?
**Answer:** `next/image` component automatically:
- Resizes images for device
- Converts to modern formats (WebP, AVIF)
- Lazy loads images
- Serves from CDN
- Prevents layout shift

**Benefits:**
- Significant performance improvements
- Automatic optimization
- No manual configuration needed

---

### 29. How to prevent unnecessary re-rendering?
**Answer:**
**Server Components:**
- No re-rendering (render on server)

**Client Components:**
- `React.memo()` for stable props
- `useMemo()` for expensive computations
- `useCallback()` for stable references
- Avoid creating objects/arrays in render

Default to Server Components to eliminate client re-rendering.

---

### 30. What strategies prevent unnecessary data fetching?
**Answer:**
1. **Automatic deduplication**: Next.js deduplicates identical requests
2. **Caching**: Configure `fetch` cache options
3. **Request memoization**: Use `cache` function
4. **Server Components**: Optimal data fetching patterns

Leverage automatic optimizations, implement proper caching.

---

## Rendering Strategies

### 31. What is the difference between static and dynamic rendering?
**Answer:**
**Static rendering:**
- Pre-renders at build time
- Fastest load, best SEO
- Use for unchanging content

**Dynamic rendering:**
- Renders per request
- Fresh data each time
- Use for user-specific or frequently changing content

Next.js chooses automatically based on usage. Configure with `dynamic` route segment config.

---

### 32. What is Partial Prerendering?
**Answer:** Experimental feature combining static and dynamic rendering:
- Pre-renders static parts
- Streams dynamic parts
- Best of both worlds

Use for pages with mixed static/dynamic content. Optimal balance of performance and freshness.

---

### 33. What is Suspense and streaming?
**Answer:**
**Suspense:**
- Show loading states during data fetching
- Define loading boundaries

**Streaming:**
- Send HTML incrementally
- Progressive page loading
- Faster perceived performance

Next.js streams HTML as Server Components render. Suspense boundaries define loading states.

---

## Forms & Validation

### 34. How to handle forms in Next.js?
**Answer:**
**Options:**
1. **Server Actions** (recommended): Simple, type-safe, no API routes
2. **Route Handlers**: Traditional API endpoints
3. **Client libraries**: React Hook Form + Server Actions

Server Actions simplify form handling with automatic serialization and type safety.

---

### 35. How to validate form inputs with Server Actions?
**Answer:** Use Zod or Yup in Server Actions:

**Process:**
1. Define validation schema (Zod)
2. Validate in Server Action
3. Return errors if invalid
4. Display errors in Client Component
5. Process valid data

Server-side validation is mandatory for security. Client-side is UX enhancement.

---

## Testing & Debugging

### 36. How to test Next.js applications?
**Answer:**
**Unit tests:**
- Jest + React Testing Library
- Test components and logic

**Integration tests:**
- Test Server Actions
- Test data flows

**E2E tests:**
- Playwright or Cypress
- Test complete flows

Mock Server Actions, use MSW for API mocking, test both Server and Client Components.

---

### 37. How to debug Server Components and Client Components?
**Answer:**
**Server Components:**
- `console.log` appears in server console
- Server-side debugging tools

**Client Components:**
- Browser DevTools
- React DevTools
- Console logs in browser

Use structured logging for production, implement proper error boundaries.

---

## Production Considerations

### 38. How to deploy Next.js applications?
**Answer:**
**Platforms:**
1. **Vercel**: Zero-config, optimal for Next.js
2. **Netlify**: Serverless deployment
3. **AWS/Google Cloud**: Full control
4. **Docker**: Containerized deployment

**Process:**
1. `next build` - Create production build
2. Configure environment variables
3. Set up CI/CD
4. Deploy to platform

Vercel provides best Next.js deployment experience.

---

### 39. How to implement graceful shutdown?
**Answer:** Handle shutdown signals:
1. Close database connections
2. Complete pending requests
3. Flush caches
4. Signal readiness to orchestrator

Essential for zero-downtime deployments and proper resource cleanup.

---

### 40. How to implement observability?
**Answer:** Three pillars:

**1. Logging:**
- Structured logs (JSON)
- Context (user, route, request ID)
- External aggregation (ELK, Datadog)

**2. Metrics:**
- Request rates, latency, errors
- Core Web Vitals
- Custom business metrics

**3. Tracing:**
- Distributed tracing
- Request flow visualization
- OpenTelemetry

Implement early for production debugging.

---

## Environment & Configuration

### 41. How to get environment variables?
**Answer:**
**Server-only** (`process.env.VAR`):
- Available in Server Components/Actions
- Not bundled to client
- Use for secrets

**Public** (`NEXT_PUBLIC_VAR`):
- Embedded at build time
- Exposed to client
- Never put secrets here

Load from `.env.local`, `.env.production`, etc.

---

### 42. What is next.config.js used for?
**Answer:** Central configuration:
- Build settings
- Redirects and rewrites
- Headers configuration
- Image domains
- Environment variables
- Custom webpack config

Essential for production optimization and deployment settings.

---

## Styling

### 43. What are CSS Modules and Tailwind CSS?
**Answer:**
**CSS Modules** (`.module.css`):
- Scoped class names
- No style conflicts
- Component-level styles

**Tailwind CSS:**
- Utility-first framework
- Rapid development
- Consistent design system

Both supported natively. Use CSS Modules for component styles, Tailwind for utility-based styling.

---

### 44. How to implement dark mode?
**Answer:**
**Approaches:**
1. CSS variables + media queries (`prefers-color-scheme`)
2. State management for theme toggle
3. Libraries (next-themes)

**Implementation:**
- Store preference in cookies/localStorage
- Toggle with state
- Use CSS variables for colors
- Respect system preference

---

## Advanced Topics

### 45. How does Next.js handle metadata?
**Answer:** Two approaches:

**Static metadata:**
Export `metadata` object in layouts/pages

**Dynamic metadata:**
Use `generateMetadata` function for dynamic values

**Includes:**
- Title, description
- Open Graph tags
- Twitter cards
- Viewport settings

Automatic HTML injection for SEO and social sharing.

---

### 46. What is generateStaticParams?
**Answer:** Generates static route parameters at build time for dynamic routes.

**Use for:**
- Pre-rendering dynamic routes
- SSG with dynamic paths
- Build-time optimization

Returns array of param objects to statically generate.

---

### 47. How to handle errors globally?
**Answer:**
**File-based error handling:**
- `error.tsx`: Route segment errors
- `global-error.tsx`: Root-level errors

**Implementation:**
- Error boundaries isolate errors
- Integrate with error tracking (Sentry)
- Provide user-friendly messages
- Enable recovery mechanisms

---

### 48. What are Route Handlers?
**Answer:** API routes in App Router (`route.ts` files).

**Features:**
- Export functions by HTTP method (`GET`, `POST`, etc.)
- Receive `Request`, return `Response`
- Full HTTP control
- REST API endpoints

Use for REST APIs, webhooks, external access.

---

### 49. How does middleware work?
**Answer:** Runs before request completes on edge runtime.

**Use cases:**
- Authentication checks
- Redirects/rewrites
- Request/response modification
- Localization
- Bot detection

Fast performance, runs globally or on specific paths.

---

## TypeScript Integration

### 50. What is type safety for params and searchParams?
**Answer:** TypeScript ensures route parameters are correctly typed.

**Benefits:**
- Autocomplete for parameters
- Compile-time error detection
- Type-safe route access

Next.js provides type inference for route parameters in Server Components.

---

### 51. How to type Server Actions?
**Answer:** Define TypeScript types for parameters and return values.

**Features:**
- Type-safe mutations
- Autocomplete
- Compile-time checking
- Integration with Zod for runtime validation

Use TypeScript types + Zod schemas for full type safety.

---

### 52. What is Zod for schema validation?
**Answer:** Runtime schema validation with TypeScript type inference.

**Benefits:**
- Type-safe validation
- Runtime checks
- TypeScript types from schemas
- Error messages

Essential for Server Actions and form validation.

---

### 53. How to type Server Component props?
**Answer:** Use TypeScript interfaces for props:

Next.js provides type inference for `params` and `searchParams`. Define custom interfaces for other props.

Type-safe props prevent runtime errors and improve DX.

---

### 54. What are utility types in TypeScript?
**Answer:** Built-in types for transformations:
- `Partial<T>`: All properties optional
- `Pick<T, K>`: Select properties
- `Omit<T, K>`: Exclude properties
- `Required<T>`: All required
- `Record<K, V>`: Object type

Reduce boilerplate, enable type transformations.

---

## Best Practices

### 55. What are common Next.js mistakes to avoid?

**1. Overusing Client Components**
❌ Making everything `'use client'`
✅ Default to Server Components

**2. Not using Server Actions**
❌ Creating API routes for simple mutations
✅ Use Server Actions for forms

**3. Fetching in useEffect**
❌ Client-side data fetching
✅ Server Component data fetching

**4. Missing error boundaries**
❌ No error.tsx files
✅ Implement error handling

**5. Ignoring caching**
❌ Fresh data every time
✅ Proper cache configuration

**6. Exposing secrets**
❌ NEXT_PUBLIC_ for secrets
✅ Server-only environment variables

---

### 56. How to optimize for production?
**Answer:**
**Performance:**
- Use Server Components
- Optimize images with next/image
- Implement caching strategies
- Code splitting
- Monitor Core Web Vitals

**Security:**
- Environment variables properly scoped
- Input validation
- HTTPS only
- Security headers
- Rate limiting

**Reliability:**
- Error boundaries
- Graceful shutdown
- Health checks
- Comprehensive logging

---

### 57. What is the rendering lifecycle in App Router?
**Answer:**
1. **Server**: Server Components render, generate HTML
2. **Stream**: HTML sent incrementally to client
3. **Hydrate**: Client Components become interactive
4. **Navigate**: Client-side routing with prefetching

Understanding lifecycle helps optimize performance and debug issues.

---

### 58. How to implement internationalization (i18n)?
**Answer:**
**Approaches:**
1. **Middleware**: Detect locale, redirect
2. **Route segments**: `[lang]` dynamic segments
3. **Libraries**: next-intl, next-i18next

**Implementation:**
- Store locale in URL or cookies
- Load translations per locale
- Use Server Components for translations
- Handle locale switching

---

### 59. What is the purpose of route groups?
**Answer:** Organize routes without affecting URLs using `(folder)` syntax.

**Use cases:**
- Organize by feature
- Different layouts for route sections
- Logical grouping
- No URL impact

Enables clean organization without changing route structure.

---

### 60. What are Next.js best practices for production?
**Answer:**

**Architecture:**
- Server Components by default
- Server Actions for mutations
- Proper error boundaries
- Comprehensive caching

**Performance:**
- Image optimization
- Code splitting
- Minimize client JavaScript
- Monitor Core Web Vitals

**Security:**
- Server-side validation
- Proper secret management
- Input sanitization
- Security headers (helmet)

**Developer Experience:**
- TypeScript strict mode
- Comprehensive types
- Testing coverage
- Error tracking (Sentry)

**Deployment:**
- Environment-specific configs
- CI/CD pipeline
- Zero-downtime deployments
- Monitoring and alerting

---

**Last Updated:** December 2024
**Total Questions:** 60 (Concise & Production-Ready)
