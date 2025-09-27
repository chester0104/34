# RequestContext Storage Mechanism

The diagram below illustrates the revised mechanism for storing and retrieving `RequestContext` to prevent race conditions with parallel requests.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant AuthGuard
    participant TransactionInterceptor
    participant CtxDecorator as @Ctx() Decorator
    participant Resolver

    Client->>Server: GraphQL Request (Mutation A, Mutation B in parallel)
    
    par
        Server->>AuthGuard: Process Mutation A
        AuthGuard->>AuthGuard: Create RequestContext A
        AuthGuard->>Server: Store {handlerA: contextA} in Map on req
    and
        Server->>AuthGuard: Process Mutation B
        AuthGuard->>AuthGuard: Create RequestContext B
        AuthGuard->>Server: Store {handlerB: contextB} in Map on req
    end
    
    par
        Server->>TransactionInterceptor: Process Mutation A
        TransactionInterceptor->>Server: Get contextA from Map via handlerA
        TransactionInterceptor->>TransactionInterceptor: Create transactional contextA'
        TransactionInterceptor->>Server: Store {handlerA: contextA'} in Map on req (overwrite)
        
        Server->>CtxDecorator: Decorator for Mutation A
        CtxDecorator->>Server: Get contextA' from Map via handlerA
        Server->>Resolver: Execute Mutation A with contextA'
        Resolver-->>Server: 
    and
        Server->>TransactionInterceptor: Process Mutation B
        TransactionInterceptor->>Server: Get contextB from Map via handlerB
        TransactionInterceptor->>TransactionInterceptor: Create transactional contextB'
        TransactionInterceptor->>Server: Store {handlerB: contextB'} in Map on req (overwrite)

        Server->>CtxDecorator: Decorator for Mutation B
        CtxDecorator->>Server: Get contextB' from Map via handlerB
        Server->>Resolver: Execute Mutation B with contextB'
        Resolver-->>Server: 
    end
    
    Server-->>Client: Response
```

## Explanation

1.  **Parallel Mutations**: A client sends a single GraphQL request that contains two mutations, `A` and `B`, which are executed in parallel on the server.
2.  **`AuthGuard`**: The `AuthGuard` is the first to run for each mutation. It creates a `RequestContext` for each one (`contextA`, `contextB`).
3.  **Map-based Storage**: Instead of storing the context in a single property on the `request` object, each context is stored in a `Map`. The key of the map is the handler function for the mutation, and the value is the `RequestContext` instance. This isolates the contexts from each other.
4.  **`TransactionInterceptor`**: If a mutation is transactional, the `TransactionInterceptor` runs. It retrieves the correct `RequestContext` from the map using the mutation's handler. It then creates a new, transactional context and updates the map with it, overwriting the original.
5.  **`@Ctx()` Decorator**: When the resolver for the mutation is about to be executed, the `@Ctx()` decorator retrieves the correct `RequestContext` (which will be the transactional one, if applicable) from the map.
6.  **Resolver Execution**: The resolver for each mutation is executed with its own, isolated `RequestContext`, preventing any data from being overwritten or mixed up between the parallel executions.