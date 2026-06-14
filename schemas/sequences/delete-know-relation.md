# Sequence: Delete Know Relation

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as DeleteKnowRelationCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: DELETE /v1/characters/knows/{from}/to/{to}
    API->>Handler: InvokeAsync(DeleteKnowRelationCommand{FromCharacterId, ToCharacterId})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: DeleteKnowRelationAsync(transaction, DeleteKnowRelation{from, to})
    Repo->>Neo4j: MATCH (a)-[r:KNOWS]->(b) DELETE r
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
```