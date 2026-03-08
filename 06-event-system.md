# Hibernate Event System Architecture

At its core, `Session` operations in Hibernate ORM (like `save()`, `update()`, `load()`, `delete()`, `flush()`) are implemented using an Event-Driven Architecture.

When an application invokes a method on a `Session`, the `Session` essentially fires an event to the underlying `EventListenerRegistry`. A group of registered "listeners" for that specific event type handles the business logic of the operation.

This architecture decouples the API surface (`Session`) from the internal execution logic and allows developers a powerful mechanism to intercept and alter Hibernate's core behavior.

## Core Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant MS as SessionImpl (Session)
    participant Registry as EventListenerRegistry
    participant Listener as DefaultSaveOrUpdateEventListener
    participant PC as PersistenceContext

    App->>MS: save(entity)
    MS->>Registry: fire SaveOrUpdateEvent
    Registry->>Listener: onSaveOrUpdate(event)
    
    Note over Listener: Checks entity state (transient vs detached)
    
    Listener->>PC: update entity state / queue action
    PC-->>Listener: ok
    Listener-->>Registry: completed
    Registry-->>MS: returned
    MS-->>App: Identifier returned
```

### 1. `EventType`
The `org.hibernate.event.spi.EventType` class dictates the supported event types in Hibernate. For almost every operation, there is a corresponding event type.
*   `EventType.SAVE_UPDATE` -> `SaveOrUpdateEvent`
*   `EventType.LOAD` -> `LoadEvent`
*   `EventType.DELETE` -> `DeleteEvent`
*   `EventType.FLUSH` -> `FlushEvent`
*   `EventType.PRE_UPDATE` -> `PreUpdateEvent`
*   `EventType.POST_COMMIT_INSERT` -> `PostInsertEvent`

### 2. `EventListenerRegistry`
This service (`org.hibernate.event.service.spi.EventListenerRegistry`) acts as a central hub holding the mapping of `EventType`s to exactly one `EventListenerGroup`. The registry is initialized during the Bootstrapping phase.

### 3. `EventListenerGroup`
An `EventListenerGroup` contains a chain of listener implementations registered to trigger when a specific event fires.
By default, Hibernate registers its own core implementations (the "Default Listeners").

### 4. Default Listeners
Hibernate implements its entire core functionality via these listeners. 
For example, the default behavior of `Session.load()` is completely contained within `org.hibernate.event.internal.DefaultLoadEventListener`. 
*   If you call `save()`, `DefaultSaveEventListener` checks the entity state cascade relationships, assigns an Identifier using the correct Generator, and pushes an `EntityInsertAction` to the `ActionQueue` to be flushed later.

## Customizing the Event System

The power of this architecture is that applications can inject their own listeners into the `EventListenerGroup`.

Developers do this for concerns like:
*   **Auditing / History**: A custom `PostInsertEventListener` or `PostUpdateEventListener` that intercepts the event and writes the state to an "audit log" table. Envers, the Hibernate auditing module, heavily relies on the Event System.
*   **Security Restrictions**: A `PreDeleteEventListener` could throw an exception if the currently authenticated user lacks the necessary database-level roles.
*   **Data Consistency Policies**: Automatically updating a `lastModifiedDate` property whenever a `PreUpdateEvent` occurs.

### Registration

Custom listeners are typical registered during the `SessionFactory` bootstrap phase:

```java
StandardServiceRegistry registry = ...;
Metadata metadata = ...;

EventListenerRegistry eventRegistry = registry.getService(EventListenerRegistry.class);

// Add listener to the end of the existing chain
eventRegistry.getEventListenerGroup(EventType.POST_INSERT)
             .appendListener(new MyAuditLogPostInsertListener());

// Or completely replace Hibernate's core logic (Dangerous!)
// eventRegistry.getEventListenerGroup(EventType.LOAD).clear();
// eventRegistry.getEventListenerGroup(EventType.LOAD).appendListener(...);
```

### JPA Entity Listeners (Callbacks)
It is important to note that the JPA specification defines a callback model using annotations like `@PrePersist`, `@PostLoad`, and `@PreUpdate`.
Hibernate implements the JPA callback model **on top of** its native Event System by registering default listeners that inspect the entity for these annotations and invoke the annotated methods when triggered.
