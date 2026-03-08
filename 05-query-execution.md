# Hibernate Query Execution Architecture

Hibernate 6 introduced a massively overhauled query execution engine. The long-standing legacy query translation system was replaced with a modern, strongly-typed pipeline that clearly separates semantic meaning from SQL generation.

The pipeline for executing a JPQL, HQL, or Criteria query involves multiple distinct phases of translation, modeling, and execution planning.

## The Query Pipeline

The lifecycle of an HQL/JPQL string follows a structured path before it ever hits the database:

```mermaid
graph TD
    HQL[HQL / JPQL String] -->|ANTLR Parser| CST[Concrete Syntax Tree]
    CST -->|Semantic Analyzer| SQM[Semantic Query Model]
    Crit[CriteriaBuilder API] --> SQM
    
    SQM -->|Dialect specific translation| SQLAST[SQL Abstract Syntax Tree]
    SQLAST -->|Execution Planner| Plan[Execution Plan]
    
    Plan -.->|Cached| PlanCache[(QueryPlanCache)]
    
    Plan -->|Execute| JDBC[JDBC PreparedStatement]
    
    JDBC -->|ResultSet handling| Extractor[Result Extractor / Assembler]
    Extractor --> Objects[Java Domain Objects]
```

### 1. Parsing: HQL to CST
The raw HQL or JPQL string (e.g., `SELECT u FROM User u WHERE u.status = 'ACTIVE'`) is passed into an ANTLR-generated parser. The parser performs lexical analysis and builds a **Concrete Syntax Tree (CST)**, representing the raw grammatical structure of the query.

### 2. Semantic Analysis: CST to SQM
The CST is then deeply analyzed and validated against the application's domain model (the `Runtime Metamodel`).
The output is the **Semantic Query Model (SQM)** (`org.hibernate.query.sqm.tree.SqmStatement`).

*   SQM is completely agnostic to the underlying RDBMS dialect.
*   It is strongly typed. Variable references (`u`), property paths (`u.status`), and operators (`=`) are resolved to their corresponding `EntityType`, `Attribute`, and implicit type conversions.
*   Note: The JPA Criteria API directly constructs an SQM representation, completely bypassing Phase 1.

### 3. Dialect Translation: SQM to SQL AST
Once SQM is validated, Hibernate translates it into a **SQL Abstract Syntax Tree (SQL AST)** (`org.hibernate.sql.ast.tree.Statement`).

*   This translation is highly specialized and depends directly on the configured `Dialect` (e.g., PostgreSQL, Oracle, SQL Server).
*   The dialect knows how to correctly construct pagination (`OFFSET`/`FETCH`), string concatenations, type casting, and JSON functions that differ vastly across database vendors.
*   The SQL AST represents the exact conceptual SQL query that will be executed, built of `TableReference`, `ColumnReference`, and specific `SqlFunction` nodes.

### 4. Execution Planning
Hibernate generates an **Execution Plan** from the SQL AST. The execution plan understands:
1.  The final, static JDBC SQL `String` to be sent to the database.
2.  How to correctly bind `Query` parameters (named or positional) to the `PreparedStatement` index.
3.  How to iterate the JDBC `ResultSet` and reconstruct the requested object graph (Entity hydration). If the query requested an entity (e.g., `SELECT u FROM User u`), the execution plan connects with the `EntityPersister` (Phase 5).

To prevent this expensive parsing and translation cost on every query execution, the compiled Execution Plan is cached in the `QueryPlanCache` (keyed by the original HQL string).

### 5. Execution and Extraction (Hydration)
When the application invokes `query.getResultList()`, Hibernate:
1.  Requests a `Connection` via the `JdbcCoordinator`.
2.  Prepares the statement and binds the parameters.
3.  Executes the statement.
4.  Processes the `ResultSet`. Using the definition created in Phase 4, the `ResultSet` is read column by column. The raw column values are passed to the `Type` system to instantiate the Java values, load them into the persistence context (if necessary), and assemble the final `List<User>`.

## Specific Query Handling

*   **Native SQL Queries**: (`session.createNativeQuery(...)`) Bypass the SQM translation entirely. Hibernate still requires the application to define a `ResultSetMapping` so it knows how to convert the resulting columns into entities or scalars, but it relies on the developer to write dialect-specific valid SQL.
*   **Update / Delete Queries**: Bulk `UPDATE` or `DELETE` statements follow the same path through SQM and SQL AST but generate a different type of execution plan that does not involve `ResultSet` extraction but instead affects the in-memory state of the Persistence Context differently.
