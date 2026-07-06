# Sequence: Get Fact By Id

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as GetFactByIdQueryHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: GET /v1/facts/{id}
    API->>Handler: InvokeAsync(GetFactByIdQuery{Id})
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
        Handler->>Repo: GetFactAsync(transaction, id)
        Repo->>Neo4j: MATCH (f:Fact {id}) RETURN f.Id, f.Title, f.Content, f.Version
        Neo4j-->>Repo: record
        Repo-->>Handler: Fact
        Handler-->>API: Result<FactPayload>
        API-->>Client: 200 OK {id, title, content} + ETag: "version"

        alt Exception
            Handler-->>API: Result<Exception>
            API-->>Client: 500 Internal Server Error
        end
    end
```