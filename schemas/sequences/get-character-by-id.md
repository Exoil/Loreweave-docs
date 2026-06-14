# Sequence: Get Character By Id

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as GetCharacterByIdQueryHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: GET /v1/characters/{id}
    API->>Handler: InvokeAsync(GetCharacterByIdQuery{Id})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Handler: Convert Guid to Ulid
    Handler->>Repo: ExistsAsync(transaction, id)
    Repo->>Neo4j: MATCH (c:Character {id}) RETURN exists
    Neo4j-->>Repo: {exists}
    Repo-->>Handler: ExistsResult

    alt Character not found
        Handler-->>API: Result<NotFoundException>
        API-->>Client: 404 Not Found
    else Character exists
        Handler->>Repo: GetAsync(transaction, id)
        Repo->>Neo4j: MATCH (c:Character {id}) RETURN c
        Neo4j-->>Repo: Character{id, name, version}
        Repo-->>Handler: Character
        Handler->>Handler: Map to CharacterPayload (Ulid→Guid)
        Handler-->>API: Result<CharacterPayload{id, name, version}>
        API-->>Client: 200 OK + ETag header

        alt Exception
            Handler-->>API: Result<Exception>
            API-->>Client: 500 Internal Server Error
        end
    end
```