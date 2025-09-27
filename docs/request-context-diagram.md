## RequestContext Storage Mechanism

The RequestContext is stored on the incoming request object to make it available to various parts of the stack, from middleware and guards to resolvers and services.

Previously, the RequestContext instance was stored directly on the `req` object against a single key. This could lead to a race condition where concurrent requests could potentially overwrite one another's context.

To solve this, the `RequestContext` is now stored in a `Map` on the `req` object.

```mermaid
graph TD
    subgraph "Request"
        req
    end

    req -- "req[REQUEST_CONTEXT_MAP_KEY]" --> Map

    subgraph Map
        direction LR
        Handler1 --- Context1
        Handler2 --- Context2
        TransactionContext --- TransactionHandler
    end


    subgraph "GraphQL Resolvers"
      Resolver1
      Resolver2
    end
    subgraph "REST Handlers"
      Handler1
      Handler2
    end

    Resolver1 -- "Uses" --> CtxDecorator
    Handler1 -- "Uses" --> CtxDecorator

    CtxDecorator -- "Reads from" --> Map
```

### How it works:

1.  When a request comes in, the `AuthGuard` creates a `RequestContext`.
2.  This `RequestContext` is stored in a `Map` on the `req` object. The key is the handler function for the current resolver or route handler.
3.  For field resolvers in a GraphQL query, which do not have their own "base" context, they will re-use the context of the parent query/mutation. This is achieved by the `Ctx` decorator falling back to the first context it finds in the map.
4.  When a method is wrapped in a `@Transaction()` decorator, the `TransactionInterceptor` creates a new transactional `RequestContext`. This new context is then stored in the same `Map`, but keyed to that specific transactional handler.
5.  The `Ctx` decorator, when used in a resolver/handler, will first look for a `RequestContext` in the map that is keyed to the current handler. This ensures that transactional methods get their specific transactional context.
6.  If no specific context is found for the handler, it falls back to the "base" context for that request.

This mechanism ensures that each request's context is isolated, preventing race conditions, while also allowing for specific contexts to be used for things like database transactions.