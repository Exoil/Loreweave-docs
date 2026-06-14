# Sequence: Delete Character

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as DeleteCharacterCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: DELETE /v1/characters/{id}
    API->>Handler: InvokeAsync(DeleteCharacterCommand{Id})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: ExistsAsync(transaction, id)
    Repo->>Neo4j: MATCH (c:Character {id}) RETURN exists
    Neo4j-->>Repo: {exists}
    Repo-->>Handler: ExistsResult

    alt Character not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Character exists
        Handler->>Repo: DeleteAsync(transaction, DeleteCharacter{Id})
        Repo->>Neo4j: MATCH (c:Character {id}) DETACH DELETE c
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