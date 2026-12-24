# Intercepting requests: per-call headers, capturing responses

Endpoint methods hide the HTTP requests they send. To act on every request or response, add an interceptor to the entry endpoint's HTTP client (see [entry-endpoint.md](entry-endpoint.md) for how to pass one in):

| Language | Interceptor |
| --- | --- |
| C# | `DelegatingHandler` (with DI: `.AddHttpMessageHandler(...)` after `AddTypedRest()`) |
| Kotlin / Java | OkHttp `Interceptor` (`OkHttpClient.Builder().addInterceptor(...)`) |
| Rust | Struct implementing `HttpClient` around an inner `HttpClient`, passed to the builder's `http_client()` |
| TypeScript | Subclass of `DelegatingHttpClient`, passed as fifth constructor argument |

An interceptor sees each request before it is sent and each response before TypedRest processes it. Several interceptors can be chained on one client; the outermost one sees each request first and each response last (C#: the handler passed to `HttpClient`, or the first one registered with DI; OkHttp: the first one added; Rust: the outer `HttpClient`; TypeScript: the outer `DelegatingHttpClient`). TypedRest ships a request context interceptor. OAuth token refresh is also handled by interceptors (see [entry-endpoint.md](entry-endpoint.md#authentication)).

## Per-call headers (request context)

For headers that belong to one call (correlation IDs, tenant IDs, idempotency keys), use the built-in request context. Do not add header parameters to endpoint methods or subclass endpoints for this.

| Language | Interceptor on the HTTP client | Around the call |
| --- | --- | --- |
| C# | `new HttpClient(new RequestContextHandler(new HttpClientHandler()))`, or `.AddRequestContext()` after `AddTypedRest()` | `using (RequestContext.Begin(new() { Headers = { ["X-Correlation-Id"] = id } })) { ... }` |
| Kotlin | `OkHttpClient().withRequestContext()` | `RequestContext.use(RequestContext(headers = ...)) { ... }` |
| Java | `new OkHttpClient.Builder().addInterceptor(new RequestContextInterceptor()).build()` | `RequestContext.use(new RequestContext(headers), () -> ...)` (a `Callable`) |
| Rust | `.http_client(RequestContextHttpClient::new(reqwest::Client::new()))` | `RequestContext::new().with_header("X-Correlation-Id", value).scope(async { ... }).await` |
| TypeScript | `new RequestContextHttpClient(asyncLocalRequestContext)` as fifth constructor argument | `withRequestContext({ headers }, () => ...)` |

`asyncLocalRequestContext` and `withRequestContext` come from `typedrest/node` (Node.js, Bun, Deno, Workers with Node.js compatibility); everything else from `typedrest/http`. Browsers have no async context: use `new RequestContextHttpClient(new FixedRequestContextStorage(context))`, which applies one context to every request of that client, and create one client per context (e.g., per user action). Each client has its own link and ETag caches, so reuse it while the context stays the same.

Things to get right:

- Context headers replace headers of the same name, including TypedRest's own (`If-Match`, `Accept`). The innermost nested context wins; contexts are not merged.
- C#: the context is an `AsyncLocal`; it flows across `await` and into tasks started in the scope, including background requests such as lazy link lookups and Server-Sent Events reconnects. TypeScript: `AsyncLocalStorage` likewise reaches async work started inside `withRequestContext()`, including SSE reconnects.
- JVM: the context is a `ThreadLocal` and only reaches requests on the thread that called `use()`. The `typedrest-reactive` endpoints (polling, streaming, SSE) run on RxJava's I/O scheduler and do not see it. In coroutines, call `use()` inside the coroutine around the blocking TypedRest calls, not around dispatcher switches.
- Rust: the context is a Tokio task-local. Streams send their requests when consumed, so consume them inside the future passed to `scope()`. Tasks started with `tokio::spawn()` do not inherit it; call `scope()` on `RequestContext::current()` for the spawned future.
- For W3C `traceparent`, you may not need a request context: .NET `HttpClient` sends it for the current `Activity` (TypedRest starts one per endpoint call, source name `TypedRest`); on the JVM and in TypeScript, use the OpenTelemetry instrumentation for OkHttp and `fetch`; in Rust, `reqwest-tracing` with the `middleware` feature of `typedrest`.

## Capturing responses (own interceptor)

TypedRest has no built-in helper for seeing the raw responses behind a call (audit logs, debugging). Write an interceptor on the HTTP client. It works on its own; to also log the request context's headers, register it inside the request context interceptor:

| Language | Interceptor | Read a copy of the body |
| --- | --- | --- |
| C# | Subclass `DelegatingHandler`; register with `.AddHttpMessageHandler(...)` (after `.AddRequestContext()`) | `await response.Content.LoadIntoBufferAsync()`, then `ReadAsStringAsync()` |
| Kotlin / Java | Implement OkHttp `Interceptor`; `addInterceptor(...)` (after `RequestContextInterceptor`) | `response.peekBody(maxBytes).string()` |
| Rust | Implement `HttpClient`; pass to the builder, or as inner client of `RequestContextHttpClient` | `response.bytes().await?` consumes the response, so rebuild it from an `http::Response` with the same status, headers and body |
| TypeScript | Subclass `DelegatingHttpClient`, override `send()`; pass as fifth constructor argument, or as inner client of `RequestContextHttpClient` | `await response.clone().text()` |

Things to get right:

- The interceptor sees one response per HTTP request, not per endpoint method (lazy link lookups, read-then-write updates), and sees error responses before TypedRest turns them into exceptions.
- Reading the body waits for all of it. Only read text bodies such as JSON (check the `Content-Type`); skip binary content (blob downloads) and streams (`text/event-stream`). For streaming endpoints that return JSON, use a client without the interceptor or check the request URI in it.
- `304 Not Modified` has no body, even when TypedRest returns a cached entity.
- Rust: if the project already uses `reqwest-middleware`, enable the `middleware` feature of `typedrest` and pass its `ClientWithMiddleware` instead of implementing `HttpClient`.
- Redact secrets (cookies, tokens) and personal data before logging headers and bodies.

Details and full examples: https://typedrest.net/tutorials/intercepting-requests/
