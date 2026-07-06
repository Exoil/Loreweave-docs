# Sequence: Delete Fact

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as DeleteFactCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: DELETE /v1/facts/{id}
    API->>Handler: InvokeAsync(DeleteFactCommand{Id})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: FactExistsAsync(transaction, id)
    Repo->>Neo4j: MATCH (f:Fact {id}) RETURN f.Version
    Neo4j-->>Repo: {exists, version}
    Repo-->>Handler: EntityExistence

    alt Fact not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Fact exists
        Handler->>Repo: DeleteAsync(transaction, DeleteFact{Id})
        Repo->>Neo4j: MATCH (f:Fact {id}) DETACH DELETE f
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