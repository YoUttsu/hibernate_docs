# Hibernate Bootstrapping Architecture

Bootstrapping in Hibernate refers to the process of initializing the ORM framework, reading configurations, building metadata from entity mappings, and ultimately producing a `SessionFactory`.

Starting from Hibernate 5.x, the bootstrapping API was redesigned to be highly modular and programmatic, distinguishing between two major phases: building the **ServiceRegistry** and building the **Metadata**.

## The Two-Phase Bootstrap

The process of building a `SessionFactory` typically follows this flow:

```mermaid
graph TD
    subgraph "Phase 1: Services"
        SRB[StandardServiceRegistryBuilder]
        SR[StandardServiceRegistry]
    end

    subgraph "Phase 2: Metadata & SessionFactory"
        MDS[MetadataSources]
        MDB[MetadataBuilder]
        MD[Metadata]
        SFB[SessionFactoryBuilder]
        SF[SessionFactory]
    end

    CFG[hibernate.cfg.xml / Code] -->|Configures| SRB
    SRB -->|build| SR
    SR -->|passed to| MDS
    MDS -->|addAnnotatedClass / addResource| MDS
    MDS -->|getMetadataBuilder| MDB
    MDB -->|build| MD
    MD -->|getSessionFactoryBuilder| SFB
    SFB -->|build| SF
```

### 1. ServiceRegistry (`org.hibernate.service.ServiceRegistry`)

The `ServiceRegistry` acts as an IoC (Inversion of Control) container for Hibernate's internal services. Services are specialized components that provide specific functionality, such as database connectivity (`ConnectionProvider`), dialect resolution (`DialectResolver`), or transaction management (`TransactionCoordinatorBuilder`).

*   **`BootstrapServiceRegistry`**: The most basic registry, containing services needed just to build more complex registries (e.g., classloading, byte-code enhancement services).
*   **`StandardServiceRegistry`**: The primary registry containing all the standard services needed for Hibernate to function. It is built using the `StandardServiceRegistryBuilder`.

```java
StandardServiceRegistry standardRegistry = new StandardServiceRegistryBuilder()
    .configure("hibernate.cfg.xml") // Loads settings from XML
    .applySetting("hibernate.connection.url", "jdbc:postgresql://localhost/mydb") // Or programmatic
    .build();
```

### 2. Metadata (`org.hibernate.boot.Metadata`)

Once the services are running, Hibernate needs to construct a complete, unified metamodel of the application's domain objects (entities) and how they map to the database schema.

*   **`MetadataSources`**: The entry point for providing mapping information. You tell Hibernate where to find annotations (classes, packages) or mapping XML files (`hbm.xml` or `orm.xml`).
*   **`MetadataBuilder`**: Allows customizations to how metadata is processed (e.g., applying naming strategies, registering custom types).
*   **`Metadata`**: The fully parsed and resolved object model of your mappings. It contains `PersistentClass` models, collection bindings, identifier generators, etc.

```java
MetadataSources sources = new MetadataSources(standardRegistry)
    .addAnnotatedClass(User.class)
    .addAnnotatedClass(Order.class);

Metadata metadata = sources.getMetadataBuilder()
    .applyPhysicalNamingStrategy(new CamelCaseToUnderscoresNamingStrategy())
    .build();
```

### 3. SessionFactory (`org.hibernate.SessionFactory`)

The final step is converting the complete `Metadata` and the `ServiceRegistry` into a `SessionFactory`.

*   **`SessionFactoryBuilder`**: Allows final tweaks before the factory is produced, such as registering interceptors, statement inspectors, or configuring multi-tenancy.
*   **`SessionFactoryOptions`**: An immutable snapshot of all configuration settings, metadata configurations, and service registries bound to the resulting factory.

```java
SessionFactory sessionFactory = metadata.getSessionFactoryBuilder()
    .applyInterceptor(new MyCustomInterceptor())
    .build();
```

## Internal Bootstrapping Modules

The bootstrapping process heavily engages the `org.hibernate.boot` package. Key classes include:

*   **`org.hibernate.boot.model.process.spi.MetadataBuildingProcess`**: Coordinates the entire process of scanning classes, reading annotations, parsing XML, and binding them to the internal metamodel representations.
*   **`org.hibernate.cfg.Configuration`**: This is the legacy, pre-5.0 unified API. Internally, it still delegates to the modern two-phase `ServiceRegistry` and `Metadata` builder approach, but remains for backward compatibility.

## Service Loading Mechanism

Hibernate uses Java's `ServiceLoader` mechanism along with its own `org.hibernate.boot.registry.classloading.spi.ClassLoaderService` to automatically discover and register services on the classpath. For example, if you include `hibernate-hikari` on the classpath, Hibernate discovers the `ConnectionProvider` integration for HikariCP automatically during the `ServiceRegistry` bootstrapping phase.
