# Sequence: Connect Fact To Character

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as ConnectFactToCharacterCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: PUT /v1/characters/{characterId}/facts/{factId}
    API->>Handler: InvokeAsync(ConnectFactToCharacterCommand{CharacterId, FactId})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: CharacterExistsAsync(transaction, characterId)
    Repo->>Neo4j: MATCH (ch:Character {id}) RETURN ch.Version
    Neo4j-->>Repo: {exists, version}
    Repo-->>Handler: EntityExistence

    alt Character not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Character exists
        Handler->>Repo: FactExistsAsync(transaction, factId)
        Repo->>Neo4j: MATCH (f:Fact {id}) RETURN f.Version
        Neo4j-->>Repo: {exists, version}
        Repo-->>Handler: EntityExistence

        alt Fact not found
            Handler-->>API: Result<NotFoundException>
            API-->>Client: 404 Not Found
        else Fact exists
            Handler->>Repo: FactConnectionExistsAsync(transaction, characterId, factId)
            Repo->>Neo4j: MATCH (ch)-[r:HAS_FACT]->(f) RETURN count(r) > 0
            Neo4j-->>Repo: {exists}
            Repo-->>Handler: bool

            alt Connection already exists
                Handler-->>API: Result<ConflictException>
                API-->>Client: 409 Conflict
            else Not connected yet
                Handler->>Repo: ConnectFactToCharacterAsync(transaction, characterId, factId)
                Note over Repo,Neo4j: MERGE keeps a single HAS_FACT connection —<br/>no duplicates for the same pair
                Repo->>Neo4j: MATCH (ch), (f) MERGE (ch)-[:HAS_FACT]->(f)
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
        end
    end
```