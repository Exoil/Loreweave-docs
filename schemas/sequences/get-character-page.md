# Sequence: Get Character Page

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as GetCharacterPageQueryHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: GET /v1/characters?number=1&size=10&sortType=Name&sortOrder=Asc
    API->>Handler: InvokeAsync(GetCharacterPageQuery{Number, Size, SortType, SortOrder})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: GetAsync(transaction, GetCharacterPage{Number, Size, SortType, SortOrder})
    Repo->>Neo4j: MATCH (c:Character) OPTIONAL MATCH (c)-[:KNOWS]->(k) RETURN c, collect(k.id) ORDER BY ... SKIP ... LIMIT ...
    Neo4j-->>Repo: List<CharacterWithRelations>
    Repo-->>Handler: IReadOnlyCollection<CharacterWithRelations>
    Handler->>Handler: Map each to CharacterPayloadWithRelations (Ulid→Guid for id and knowCharacterIds)
    Handler-->>API: Result<IReadOnlyCollection<CharacterPayloadWithRelations>>
    API-->>Client: 200 OK [{id, name, knowCharacterIds}]

    alt Exception
        Handler->>Neo4j: error
        Handler-->>API: Result<Exception>
        API-->>Client: 500 Internal Server Error
    end
```