# Sequence: Update Character

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as UpdateCharacterCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: PUT /v1/characters/{id} {name} + If-Match: version
    API->>Handler: InvokeAsync(UpdateCharacterCommand{Id, Name, Version})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: ExistsAsync(transaction, id)
    Repo->>Neo4j: MATCH (c:Character {id}) RETURN c.version
    Neo4j-->>Repo: {exists, version}
    Repo-->>Handler: ExistsResult

    alt Character not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Version mismatch (optimistic concurrency)
        Handler-->>API: Result<PreconditionException>
        API-->>Client: 412 Precondition Failed
    else Version matches
        Handler->>Repo: UpdateAsync(transaction, id, UpdateCharacter{Name})
        Repo->>Neo4j: MATCH (c:Character {id}) SET c.name, c.version++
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