# Sequence: Update Fact

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as UpdateFactCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: PUT /v1/facts/{id} {title, content} + If-Match: version
    API->>Handler: InvokeAsync(UpdateFactCommand{Id, Title, Content, Version})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: FactExistsAsync(transaction, id)
    Repo->>Neo4j: MATCH (f:Fact {id}) RETURN f.Version
    Neo4j-->>Repo: {exists, version}
    Repo-->>Handler: EntityExistence

    alt Fact not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Version mismatch (optimistic concurrency)
        Handler-->>API: Result<PreconditionException>
        API-->>Client: 412 Precondition Failed
    else Version matches
        Handler->>Repo: UpdateAsync(transaction, UpdateFact{Id, Title, Content, Version})
        Repo->>Neo4j: MATCH (f:Fact {id}) SET f.Title, f.Content, f.Version++
        Neo4j-->>Repo: ok
        Repo-->>Handler: ok
        Handler->>Neo4j: CommitAsync()
        Handler-->>API: Result (success)
        API-->>Client: 204 No Content

        alt Exception
            Handler->>Neo4j: RollbackAsync()
            Handler-->>API: Result<Exception>
            API-->>Client: 500 Internal Server Error
        end
    end
```