# Hibernate Persister Architecture

The Persister architecture in Hibernate ORM is arguably one of its most critical components. While the boot-time metamodel defines *what* is mapped, the Persisters define *how* it is mapped at runtime—specifically, how state is transferred between Java object graphs and rows in a relational database.

Persisters are the components responsible for generating and executing the SQL `INSERT`, `UPDATE`, `DELETE`, and basic un-parameterized `SELECT` (by ID) strings based on the structural metadata of entities and collections.

## The Role of a Persister

A Persister (`org.hibernate.persister.entity.EntityPersister` or `org.hibernate.persister.collection.CollectionPersister`) implements the persistence contract for a particular mapped entity class or mapped collection role.

```mermaid
graph TD
    S[Session / EntityManager] -->|State transitions via ActionQueue| PC(PersistenceContext)
    PC -->|Triggers SQL generation| EP
    
    subgraph "Persisters"
        EP[EntityPersister]
        CP[CollectionPersister]
    end
    
    EP -->|Generates Basic SQL| SQL[Static SQL Strings]
    EP -->|Interacts with| Cache[Second Level Cache]
    CP --> SQL
    CP --> Cache
    
    SQL --> JDBC[JDBC Coordinator]
```

## EntityPersister (`org.hibernate.persister.entity.EntityPersister`)

For every entity class discovered during bootstrapping, Hibernate creates a corresponding `EntityPersister` instance. This instance is immutable and thread-safe, owned by the `SessionFactory`.

The default implementation hierarchy is extensive, centered around `org.hibernate.persister.entity.AbstractEntityPersister`.

### Responsibilities:
1.  **State Extraction and Injection**: Using Java Reflection or bytecode-generated proxies, the `EntityPersister` extracts values from objects (to populate JDBC `PreparedStatement` parameters) and injects values into newly instantiated objects (from a JDBC `ResultSet`).
2.  **SQL Generation**: At startup, it pre-computes static SQL strings for basic CRUD operations. For example, it pre-generates the `INSERT` statement containing the relevant columns, the `UPDATE` statement, and the `DELETE` statement.
3.  **Property Mapping**: It knows the table and column names for each mapped property. It handles joins for complex entity models (e.g., table-per-class hierarchy, joined subclass hierarchy).
4.  **Second-Level Caching**: It acts as the gateway to the L2 Cache region configured for the entity. If `session.get(User.class, 1L)` is called, the persister checks the cache before emitting a `SELECT`.
5.  **Optimistic Locking**: It manages the extraction and validation of the version column (if optimistic locking is enabled via `@Version`).

### Key Implementations
*   **`SingleTableEntityPersister`**: Used when an entire inheritance hierarchy is mapped to a single table (with a discriminator column). This is the default and most performant strategy.
*   **`JoinedSubclassEntityPersister`**: Used when each subclass is mapped to its own table, and the superclass table holds common data (`@Inheritance(strategy = InheritanceType.JOINED)`). It generates complex SQL `JOIN` statements to reconstruct the full object state.
*   **`UnionSubclassEntityPersister`**: Used for table-per-concrete-class strategies.

## CollectionPersister (`org.hibernate.persister.collection.CollectionPersister`)

Similarly, `CollectionPersister` instances exist for every mapped collection type in the domain model.

### Responsibilities:
1.  **Collection Initializations**: Generating the `SELECT` statements required to initialize a lazy collection (e.g., retrieving all `Order` rows associated with a `User`).
2.  **Collection Updates**: Knowing how to insert, update, or delete rows in an association table (many-to-many) or how to update the foreign key column (one-to-many).
3.  **Collection Caching**: Integrating with the L2 collection cache region.

### Examples
*   **`BasicCollectionPersister`**: Used for standard one-to-many or many-to-many collections.
*   **`OneToManyPersister`**: Optimized for inverse one-to-many associations where the collection elements manage the relationship via an `EntityPersister`.

## The ActionQueue Connection

During a transactional flush, the `Session` examines its `PersistenceContext` to find instances that have been modified (dirty checking). It builds an internal `ActionQueue` containing an ordered list of operations:
*   `EntityInsertAction`, `EntityUpdateAction`, `EntityDeleteAction`
*   `CollectionUpdateAction`, `CollectionRemoveAction`, etc.

When these actions execute, they directly invoke the associated `Persister` to perform the actual database synchronization. The Persister delegates the execution to the `JdbcCoordinator`, which manages the `PreparedStatement` and the JDBC batching logic.
