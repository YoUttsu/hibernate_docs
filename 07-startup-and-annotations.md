# Hibernate Startup and Annotation Scanning: A Deep Dive

When your application starts (often a Spring Boot app), a lot of magic happens before your server even accepts its first web request. How does the application look at your Java classes and suddenly know how to build a database schema from them?

Let's break down exactly what happens and where the code lives that handles it.

## 1. Class Discovery
Before Hibernate can process annotations, it needs to find the classes that have them.
*   **In pure Hibernate**: You explicitly tell it by calling `metadataSources.addAnnotatedClass(User.class)`.
*   **In Spring Boot**: Spring Data JPA uses an entity scanner (e.g., `EntityScanner` in Spring Framework) that looks through your packages for any class annotated with `@Entity`, `@MappedSuperclass`, or `@Embeddable`. Spring then passes this list of classes to Hibernate's bootstrapping API.

## 2. Processing Annotations (The `AnnotationBinder`)

Once Hibernate has the list of classes, compiling them into a workable "Metamodel" is arguably the hardest job it performs at startup.

**Where does this happen?**
Look at the package: `org.hibernate.boot.model.source.internal.annotations` and specifically the class **`org.hibernate.cfg.AnnotationBinder`**.

This class is a gigantic beast of a utility. It reads the raw Java Reflection data (specifically the JPA standard annotations from `jakarta.persistence.*`) and translates them into Hibernate's internal `PersistentClass` structure.

### Key Annotations and Where They Live

When the `AnnotationBinder` scans a class, here is what it looks for and what it builds:

#### `@Entity` and `@Table`
*   **What it does:** Marks the class as a persistent entity and defines the underlying database table.
*   **Hibernate's Action:** Hibernate creates an instance of `org.hibernate.mapping.RootClass` (if it's the top of an inheritance tree). It parses the `@Table(name="users")` annotation and creates a mapped `org.hibernate.mapping.Table` object.

#### `@Id` and `@GeneratedValue`
*   **What it does:** Defines the Primary Key of the table and how it is generated.
*   **Hibernate's Action:** The binder identifies the field, creates a `org.hibernate.mapping.SimpleValue` representing the column, and assigns it as the identifier property of the `RootClass`. If you use `@GeneratedValue(strategy=GenerationType.IDENTITY)`, it configures a specific `IdentifierGenerator` (e.g., `IdentityGenerator` located in `org.hibernate.id.IdentityGenerator`) that tells Hibernate to expect the database to auto-increment the ID upon `INSERT`.

#### `@Column`
*   **What it does:** Maps a single Java field (`String name;`) to a database column.
*   **Hibernate's Action:** The binder creates an `org.hibernate.mapping.Property`. It then creates an `org.hibernate.mapping.Column` (using the field name if `@Column(name="...")` isn't provided). It then determines the `org.hibernate.type.Type` (e.g., `StringType`) to bind them together.

## 3. Building the `SessionFactory`

Once the `AnnotationBinder` has parsed every class and built a massive graph of `PersistentClass` objects, Hibernate validates the mappings. It checks that foreign keys make sense, column names don't conflict, and ID generators are valid for the database dialect.

Finally, Hibernate invokes:
`SessionFactoryBuilder.build()`

**Where does this happen?**
Look in `org.hibernate.boot.internal.SessionFactoryBuilderImpl`.

This massive construct takes the parsed Metamodel and bakes it into immutable, high-performance internal classes.
1.  It iterates over every `PersistentClass` and creates an **`EntityPersister`** (see Guide 04).
2.  It iterates over every `@OneToMany` or `@ManyToMany` collection and creates a **`CollectionPersister`**.
3.  It pre-generates the static SQL strings (`INSERT INTO users ...`) for every entity so that at runtime, it never has to concatenate strings—it just binds parameters.

## Summary for Beginners
At startup, Hibernate acts like a compiler. It reads your "source code" (`@Entity` annotations), validates the syntax, and "compiles" it into a highly optimized runtime engine (`EntityPersister`s containing pre-calculated SQL strings). 

Once the `SessionFactory` is successfully built and Spring finishes initializing, your application is ready to serve requests!
