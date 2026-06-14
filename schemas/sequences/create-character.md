# Sequence: Create Character

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as CreateCharacterCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: POST /v1/characters {name}
    API->>Handler: InvokeAsync(CreateCharacterCommand{Id, Name})
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction
    Handler->>Repo: CreateAsync(transaction, CreateCharacter{Id, Name})
    Repo->>Neo4j: CREATE (c:Character {id, name, version})
    Neo4j-->>Repo: ok
    Repo-->>Handler: ok
    Handler->>Neo4j: CommitAsync()
    Handler-->>API: Result<Ulid> (success)
    API-->>Client: 201 Created + Location header

    alt Exception
        Repo->>Neo4j: error
        Handler->>Neo4j: RollbackAsync()
        Handler-->>API: Result<Exception>
        API-->>Client: 500 Internal Server Error
    end
```