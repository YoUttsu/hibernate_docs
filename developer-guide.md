# Hibernate ORM Developer & Contributor Guide

Welcome to the Hibernate ORM codebase! Navigating a massive, mature project like Hibernate can be daunting. This guide is designed to help new contributors orient themselves within the codebase, understand where key functionality lives, and learn how to test and debug their changes.

## 1. Navigating the Codebase

Hibernate ORM is partitioned into several Gradle modules. The most important ones are:

*   **`hibernate-core`**: The massive beating heart of Hibernate. Most of the time, your changes will happen here.
*   **`hibernate-envers`**: The auditing and historical versioning module.
*   **`hibernate-testing`**: Core testing infrastructure and utilities (not the tests themselves, but the tools to write tests).
*   **`hibernate-community-dialects`**: Dialects for databases not officially supported by the core team.

### `hibernate-core` Package Structure Reference

When tracking down a bug or looking to implement a feature, use this cheat sheet for the `org.hibernate.*` packages:

| If you are looking for... | Look in this package | Key Interfaces/Classes |
| :--- | :--- | :--- |
| **Startup / Configuration** | `boot`, `cfg` | `MetadataBuilder`, `ServiceRegistry`, `Configuration` |
| **Mapping Annotations / XML**| `mapping`, `metamodel`, `boot` | `AnnotationBinder`, `PersistentClass`, `Property` |
| **SQL Generation (CRUD)** | `persister` | `EntityPersister`, `CollectionPersister` |
| **SQL Generation (Queries)**| `query.sqm`, `sql.ast` | `SqmStatement`, `SqlAstTranslator` |
| **Caching (L1 and L2)** | `cache`, `engine.spi` | `PersistenceContext`, `RegionFactory` |
| **Session Operations** | `event`, `engine.spi` | `SessionImpl`, `DefaultLoadEventListener` |
| **JDBC Interactions** | `engine.jdbc` | `JdbcCoordinator`, `LogicalConnection` |
| **Database Differences** | `dialect` | `Dialect`, `PostgreSQLDialect` |

## 2. Debugging Tips

Debugging Hibernate often involves figuring out *why* a specific SQL string was generated or *why* an entity state did not flush correctly.

### Enabling TRACE Logging

The most powerful tool in your arsenal is Hibernate's internal logging. Turn it up to `TRACE` to see exactly what the engine is doing.

In your `log4j2.xml` or `logback.xml` (or equivalent test configuration):

```xml
<!-- Shows all SQL statements generated -->
<logger name="org.hibernate.SQL" level="DEBUG"/>

<!-- Shows the values bound to JDBC PreparedStatement parameters -->
<logger name="org.hibernate.orm.jdbc.bind" level="TRACE"/>

<!-- Shows how entities are being loaded and initialized from ResultSet -->
<logger name="org.hibernate.orm.jdbc.extract" level="TRACE"/>

<!-- Trace the PersistenceContext (dirty checking, state generation) -->
<logger name="org.hibernate.engine.internal.StatefulPersistenceContext" level="TRACE"/>
<logger name="org.hibernate.event.internal" level="TRACE"/>
```

*Note: For Hibernate 5 and earlier, parameter binding was logged under `org.hibernate.type.descriptor.sql.BasicBinder`.*

### Breakpoint Locations

If you need to step through the code, here are excellent places to drop a breakpoint:

*   **`org.hibernate.internal.SessionImpl.fireSaveOrUpdate()`**: To trace the beginning of a save operation.
*   **`org.hibernate.event.internal.AbstractFlushingEventListener.flushEverythingToExecutions()`**: To understand why (or why not) an entity is marked as dirty during a flush.
*   **`org.hibernate.persister.entity.AbstractEntityPersister.insert()`**: To watch the exact moment the `INSERT` statement is prepared and executed.
*   **`org.hibernate.engine.jdbc.internal.LogicalConnectionImpl.getConnection()`**: If you suspect connection leak issues or want to trace when a database connection is actually acquired.

## 3. Writing and Running Tests

Hibernate has a massive test suite. Always verify your changes by running existing tests and adding new ones.

### The Test Matrix

Hibernate relies on a profile-based testing system to run the same suite against different relational databases using Docker (via `docker_db.sh`).

The default `gradlew test` run uses H2 (an in-memory database).

To run tests against a specific database (e.g., PostgreSQL):
1.  Start the database: `./docker_db.sh postgresql`
2.  Run the tests with the profile: `./gradlew test -Pdb=pgsql_ci`

*See the `README.adoc` in the root directory for a full list of database profiles.*

### Test Case Structure

When reproducing a bug reported by a user, you should write a "Jira Test Case".
Hibernate utilizes a specialized testing framework (`BaseCoreFunctionalTestCase`) that allows you to easily specify mappings and run transactions without full container setup.

```java
import org.hibernate.testing.junit4.BaseCoreFunctionalTestCase;
import org.junit.Test;

public class MyBugReproductionTest extends BaseCoreFunctionalTestCase {

    @Override
    protected Class<?>[] getAnnotatedClasses() {
        // Return the entities involved in your test
        return new Class<?>[] { User.class, Order.class };
    }

    @Test
    public void testTheBug() {
        // The test framework provides a sessionFactory() method
        inTransaction( session -> {
            User u = new User("Alice");
            session.persist(u);
        });

        inTransaction( session -> {
            User u = session.get(User.class, 1L);
            assertEquals("Alice", u.getName());
            // Assert the fix works
        });
    }
}
```

The `inTransaction(Consumer<Session>)` utility handles opening the session, starting a transaction, committing, and closing the session automatically. Utilize it to keep your tests isolated and robust.
