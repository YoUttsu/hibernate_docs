# Hibernate Metamodel and Mapping Architecture

In Hibernate ORM, the translation between Java entity classes (domain model) and relational database structures (schema) is facilitated by its internal metadata mapping system. This process occurs during the bootstrap phase and produces what is known as the **Metamodel**.

Hibernate generally maintains two conceptually distinct types of metamodels: the **Boot-Time Metamodel** and the **Runtime Metamodel**.

## 1. Boot-Time Metamodel (`org.hibernate.mapping`)

The Boot-Time Metamodel is used exclusively during the configuration and startup phases (`MetadataBuilder.build()`). It acts as a staging area where annotations (`@Entity`, `@Table`, `@Column`, `@OneToMany`) and XML mappings (`hbm.xml`, `orm.xml`) are read, merged, validated, and normalized into a consistent internal structure.

### Key Boot-Time Artifacts:

*   **`PersistentClass`**: Represents a Java class mapped to a database table. Examples include `RootClass` (for the base of an inheritance hierarchy) and `Subclass` (for inherited entities).
*   **`Property`**: Represents an attribute or field of a mapped class (e.g., a simple property, an embedded component, or an association).
*   **`Value`**: The supertype for objects that represent "things" that can be persisted as part of a `Property`. Examples include `SimpleValue`, `Component`, `Bag`, `Set`, `ManyToOne`.
*   **`Table` and `Column`**: Relational representations corresponding directly to database artifacts.

```mermaid
classDiagram
    class PersistentClass
    class RootClass
    class Subclass
    class Property
    class Value
    class Table
    
    PersistentClass <|-- RootClass
    PersistentClass <|-- Subclass
    PersistentClass "1" *-- "many" Property : contains
    Property "1" *-- "1" Value : has type
    PersistentClass "1" --> "1" Table : mapped to
```

### The Translation (Binding) Process

The translation from the user's annotations/XML to the `PersistentClass` structure is handled by **Binders**. For example, the `AnnotationBinder` processes JPA annotations and builds the corresponding `PersistentClass` and `Property` graphs. Once fully validated, this boot-time `Metadata` model is used to generate database schema DDL (via `SchemaExport` or `SchemaUpdate`).

## 2. Runtime Metamodel (`org.hibernate.metamodel`)

After the `SessionFactory` is built, the Boot-Time Metamodel is discarded to save memory. Its information is distilled and converted into the **Runtime Metamodel**. 

The runtime metamodel is highly optimized for performance, read-only at runtime, and closely aligns with the standard JPA `Metamodel` API (`jakarta.persistence.metamodel.*`).

### Key Runtime Artifacts:

*   **`EntityPersister`**: The runtime representation of a `PersistentClass`. It knows exactly how to generate INSERT/UPDATE/DELETE/SELECT SQL statements for the specific entity.
*   **`CollectionPersister`**: The runtime representation of related collections (e.g., `Set`, `List`).
*   **`Type` System (`org.hibernate.type`)**: How Java types are bound to JDBC types. A `Type` understands how to extract data from a `ResultSet` and bind data to a `PreparedStatement`.
*   **`EntityType`, `EmbeddableType`, `Attribute`**: Core JPA constructs that allow strongly-typed criteria queries (the Criteria API).

```mermaid
graph TD
    subgraph Boot-Time
        Annotations[JPA Annotations]
        XML[orm.xml]
        BT[Boot-Time Metadata: PersistentClass, Property, Value]
    end
    
    subgraph Runtime
        RT[Runtime Metamodel / ServiceRegistry]
        EP[EntityPersister]
        CP[CollectionPersister]
        JPA[JPA Metamodel]
    end
    
    Annotations -->|AnnotationBinder| BT
    XML -->|XmlBinder| BT
    BT -->|SessionFactoryBuilder| RT
    RT --> EP
    RT --> CP
    RT --> JPA
    
    style BT fill:#f9f,stroke:#333,stroke-width:2px;
    style RT fill:#bbf,stroke:#333,stroke-width:2px;
```

## Type System Integration

The `org.hibernate.type` package is pivotal for resolving the mapping. Types tell Hibernate how to map between a Java property value and one or more columns in a JDBC `ResultSet` or `PreparedStatement`.

*   **Basic Types**: Map Java primitives, `String`, `Date`, etc., to single JDBC columns.
*   **Composite Types**: Map standard Java objects like Embeddables to multiple JDBC columns.
*   **Entity Types**: Map associations between entities. Instead of storing the full object, it maps the foreign key.
*   **Collection Types**: Manage collections of associated objects or values.

Developers often interact with the Type system when defining custom `UserType`s to map domain-specific Java classes (like `MonetaryAmount` or `JSON` structures) to standard column types.
