# Hibernate ORM: Architecture Overview

Hibernate ORM is an object/relational mapping (ORM) framework that facilitates the conversion of Java objects into relational database tables and vice versa. It provides an abstraction layer over JDBC, simplifying database interactions and transaction management while adding advanced features like caching, lazy loading, and powerful querying capabilities.

At a high level, the Hibernate architecture consists of several key layers and components working together to manage the application's persistent state.

## Core Component Architecture

The primary components that developers interact with and that form the core of the engine are illustrated in the diagram below:

```mermaid
graph TD
    subgraph "Application Layer"
        APP[Application Code]
    end

    subgraph "Hibernate Core Engine"
        SF[SessionFactory]
        S[Session / EntityManager]
        TX[Transaction]
        Q[Query / CriteriaQuery]
        CFG[Configuration / Bootstrapping]
    end

    subgraph "Underlying Infrastructure"
        JNDI[JNDI]
        JDBC[JDBC Connection]
        JTA[JTA / EntityTransaction]
        DB[(Relational Database)]
    end

    APP -->|Configures| CFG
    CFG -->|Builds| SF
    APP -->|Requests| SF
    SF -->|Opens| S
    APP -->|Interacts with| S
    S -->|Begins| TX
    S -->|Creates| Q
    S -.->|Uses| JDBC
    TX -.->|Delegates to| JTA
    JDBC --> DB
```

### Key Components

1.  **Configuration & Bootstrapping (`org.hibernate.boot`, `org.hibernate.cfg`)**:
    *   The entry point for building a Hibernate application. It reads configuration files (e.g., `hibernate.cfg.xml`, `persistence.xml`) or programmatic configurations, discovering metadata about entity mappings (annotations or XML).
    *   This layer prepares the runtime `Metamodel` and is responsible for producing the `SessionFactory`.

2.  **SessionFactory (`org.hibernate.SessionFactory`)**:
    *   A thread-safe, immutable representation of the application's database mappings and configuration.
    *   It operates as a factory for `Session` instances.
    *   It holds the second-level cache, statistics, and the comprehensive SQL statement templates and metadata required for persistence operations.
    *   Typically, there is one `SessionFactory` per database configured in the application.

3.  **Session (`org.hibernate.Session`)**:
    *   A single-threaded, short-lived object representing a conversation between the application and the persistent store. It wraps a JDBC `java.sql.Connection`.
    *   It acts as a factory for `Transaction`, `Query`, and `Criteria` instances.
    *   It holds the **first-level cache (persistence context)**, mandatory cache of persistent objects, used to navigate the object graph or look up objects by identifier.

4.  **Transaction (`org.hibernate.Transaction`)**:
    *   A single-threaded, short-lived object used by the application to specify atomic units of work.
    *   It abstracts the application from the underlying transaction implementation (JDBC or JTA).

5.  **Query (`org.hibernate.query.Query`)**:
    *   An object-oriented representation of a database query, allowing applications to query the database using Jakarta Persistence Query Language (JPQL), Hibernate Query Language (HQL), or native SQL.
    *   It provides methods to bind parameters, limit result sets (pagination), and execute the query.

## The Persistence Context & Entity States

Central to the `Session` is the **Persistence Context**, an internal registry that keeps track of the state of entity instances. Hibernate tracks entities in four primary states:

```mermaid
stateDiagram-v2
    [*] --> Transient : new
    Transient --> Persistent : save() / persist()
    Persistent --> Detached : evict() / clear() / close()
    Detached --> Persistent : update() / merge() / lock()
    Persistent --> Removed : delete() / remove()
    Removed --> [*]
```

*   **Transient**: An object newly instantiated that has never been associated with any Hibernate `Session` and has no representation in the database.
*   **Persistent**: An object associated with a unique active `Session` (and thus persistence context) and having a corresponding row in the database. Hibernate automatically detects state changes in persistent objects and synchronizes them with the database upon transaction flush.
*   **Detached**: An object that was once persistent but its associating `Session` has been closed or cleared. The object retains its state and database identifier but changes are no longer automatically tracked.
*   **Removed (Deleted)**: An object scheduled for deletion from the database at the end of the unit of work.

## High-Level Execution Flow: Persisting an Entity

When an application calls `session.persist(entity)`, the internal flow spans multiple subsystems:

```mermaid
sequenceDiagram
    participant App as Application
    participant MS as SessionImpl
    participant PC as PersistenceContext
    participant ELS as EventListenerRegistry
    participant EP as EntityPersister
    participant JDBC as JdbcCoordinator

    App->>MS: persist(entity)
    MS->>ELS: fire PersistEvent
    ELS->>PC: add to persistence context
    Note over PC: Entity becomes Persistent
    
    App->>MS: flush() or commit()
    MS->>ELS: fire FlushEvent
    ELS->>PC: check dirty state (ActionQueue)
    PC->>EP: insert/update/delete delegate
    EP->>JDBC: generate SQL & executeBatch
    JDBC-->>EP: success
    EP-->>PC: update state
    PC-->>MS: flushed
    MS-->>App: done
```

## Module Structure

The `hibernate-core` module is organized into specialized packages:

*   **`boot`**: Bootstrapping, reading metadata, building the Service Registry.
*   **`engine`**: Core internal SPIs (Service Provider Interfaces) that bridge user-facing APIs with internal implementors. Includes `SessionImplementor`, `ActionQueue`, `PersistenceContext`.
*   **`persister`**: Classes responsible for mapping entity and collection state to database tables/columns (e.g., `EntityPersister`, `CollectionPersister`).
*   **`event`**: The event-driven architecture managing persistence operations (`SaveOrUpdateEvent`, `LoadEvent`, etc.).
*   **`query`**: Implementation of HQL/JPQL parsing, the Semantic Query Model (SQM), and SQL generation paths.
*   **`type` / `usertype`**: Mapping between Java types and JDBC types.
*   **`dialect`**: RDBMS-specific configuration and SQL generation variations (PostgreSQL, Oracle, MySQL overrides).
