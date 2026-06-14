# Sequence: Create Know Relation

```mermaid
sequenceDiagram
    participant Client
    participant API as API Endpoint
    participant Handler as CreateKnowRelationCommandHandler
    participant TxFactory as TransactionFactory
    participant Repo as CharacterRepository
    participant Neo4j

    Client->>API: POST /v1/characters/knows {fromCharacterId, toCharacterId, description}
    API->>Handler: InvokeAsync(CreateKnowRelationCommand{FromCharacterId, ToCharacterId, Description})
    Handler->>Handler: Generate new Ulid id
    Handler->>TxFactory: CreateAsync()
    TxFactory-->>Handler: IAsyncTransaction

    Handler->>Repo: ExistsAsync(transaction, fromCharacterId)
    Repo->>Neo4j: MATCH (c:Character {id: from}) RETURN exists
    Neo4j-->>Repo: {exists}
    Repo-->>Handler: ExistsResult

    alt From character not found
        Handler-->>API: Result<UnprocessableContentException>
        API-->>Client: 422 Unprocessable Content
    else From character exists
        Handler->>Repo: ExistsAsync(transaction, toCharacterId)
        Repo->>Neo4j: MATCH (c:Character {id: to}) RETURN exists
        Neo4j-->>Repo: {exists}
        Repo-->>Handler: ExistsResult

        alt To character not found
            Handler-->>API: Result<UnprocessableContentException>
            API-->>Client: 422 Unprocessable Content
        else Both characters exist
            Handler->>Repo: CreateKnowRelationAsync(transaction, CreateKnowRelation{id, from, to, description})
            Repo->>Neo4j: MATCH (a),(b) CREATE (a)-[:KNOWS {id, description}]->(b)
            Neo4j-->>Repo: ok
            Repo-->>Handler: ok
            Handler->>Neo4j: CommitAsync()
            Handler-->>API: Result<Ulid> (success)
            API-->>Client: 201 Created + Location header

            alt Exception
                Handler->>Neo4j: RollbackAsync()
                Handler-->>API: Result<Exception>
                API-->>Client: 500 Internal Server Error
            end
        end
    end
```