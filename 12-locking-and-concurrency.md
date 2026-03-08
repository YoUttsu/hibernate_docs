# Hibernate Locking and Concurrency

In a high-traffic application, two users might try to edit the same `User` record at the exact same millisecond.

If Alice and Bob both load `User(id=1, name="Original")`, and Alice changes the name to "Alice" while Bob changes the name to "Bob", who wins? Without locking, whoever hits `flush()` last completely overwrites the other person's changes. This is the **Lost Update Problem**.

Hibernate provides two primary ways to solve this: **Optimistic Locking** and **Pessimistic Locking**.

## 1. Optimistic Locking (The Recommended Approach)

Optimistic locking assumes that conflicts are rare. It doesn't actually lock rows in the database; instead, it checks for conflicts right before the `UPDATE` executes.

### How it Works (The `@Version` Annotation)

You add a version field to your entity:

```java
@Entity
public class User {
    @Id @GeneratedValue...
    private Long id;
    
    @Version
    private Integer version; // Or a Timestamp
}
```

**Where the magic happens:**
Look in `org.hibernate.persister.entity.AbstractEntityPersister` and the `org.hibernate.engine.internal.Versioning` class.

1.  **Reading:** Alice and Bob both execute `session.get(User.class, 1L)`. The database returns `version = 1` for both of them. Their respective First-Level Caches store this version.
2.  **Alice Saves:** Alice completes her transaction first. During `flush()`, the `EntityPersister` looks at her `User` object, sees `version=1`, and generates this exact SQL:
    ```sql
    UPDATE users SET name='Alice', version=2 WHERE id=1 AND version=1;
    ```
3.  **The Database Acts:** The database easily finds `id=1` and `version=1` and updates the row. It returns an "affected rows count" of `1`.
4.  **Bob Saves:** A millisecond later, Bob's transaction flushes. The `EntityPersister` looks at *his* `User` object, sees `version=1` (because that's what he loaded initially), and generates the exact same SQL:
    ```sql
    UPDATE users SET name='Bob', version=2 WHERE id=1 AND version=1;
    ```
5.  **The Conflict:** The database tries to find the row. It finds `id=1`, but the `version` is now `2` (because of Alice)! The `WHERE` clause fails. The database returns an "affected rows count" of `0`.
6.  **The Exception:** The `EntityPersister` sees the `0` affected rows. It immediately throws an `org.hibernate.StaleObjectStateException` (which JPA wraps as an `OptimisticLockException`).

Alice's save succeeded. Bob's transaction completely rolls back, and you can show him an error ("This record was modified by someone else").

## 2. Pessimistic Locking (Native Database Locks)

Pessimistic locking assumes conflicts are highly likely. It asks the underlying database (e.g., PostgreSQL, MySQL) to physically lock the selected rows so no other transaction can even *read* them until you are finished.

### How it Works

You request a lock when fetching the entity, using a `LockModeType`:

```java
// Spring Data JPA example
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT u FROM User u WHERE u.id = :id")
User findByIdForUpdate(@Param("id") Long id);
```

**Where the magic happens:**
Look in the `org.hibernate.dialect.lock` package (e.g., `PessimisticWriteSelectLockingStrategy`).

1.  **Generating the Query:** When Hibernate builds the SQL AST, the `Dialect` looks at the requested `LockModeType`.
2.  **Dialect Appending:** If you are using PostgreSQL and request a `PESSIMISTIC_WRITE` lock, the PostgreSQL dialect takes the generated `SELECT` statement and appends `FOR UPDATE` to the end of it.
    ```sql
    SELECT * FROM users WHERE id = 1 FOR UPDATE;
    ```
3.  **The Database Holds the Lock:** When Alice's transaction executes this query, PostgreSQL physically locks row `id=1`. 
4.  **Bob Waits:** When Bob tries to execute the same query, his database connection will simply block (hang) until Alice's transaction either `COMMIT`s or `ROLLBACK`s.

### Lock Modes Overview

*   **`NONE`**: The default. No locking.
*   **`OPTIMISTIC`**: Ensures the `@Version` hasn't changed.
*   **`OPTIMISTIC_FORCE_INCREMENT`**: Forcefully increments the `@Version` even if no fields on the entity actually changed (useful when updating collections).
*   **`PESSIMISTIC_READ`**: Appends `FOR SHARE` (in Postgres). Others can read the row, but nobody can update it until you are done.
*   **`PESSIMISTIC_WRITE`**: Appends `FOR UPDATE`. Nobody can read *or* update the row until you are done. This is the most restrictive and safest lock, but reduces scalability.
