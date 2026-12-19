---
name: guicedee-persistence
description: "Configure GuicedEE DatabaseModule, persistence units and multiple databases. Implement Hibernate Reactive Jakarta Data repositories with type-safe sorting, limits, offset and cursor paging."
metadata:
  short-description: GuicedEE persistence and reactive Jakarta Data repositories
---

# Guiced Persistence

Guiced manages a Hibernate Reactive session factory on the Vert.x SQL clients. For the December 2026 migration the tested combination is Hibernate Reactive **5.1.0.CR3**, ORM and enhancer **8.0.0.CR2**, Jakarta Persistence **4.0.0-M8**, Vert.x **5.2.3**, Mutiny **3.3.2**, and SmallRye Mutiny Vert.x bindings **4.1.1**.

For dependency refreshes, resolve the stack from `GuicedEE/bom/Versioner/pom.xml` and `HibernateBOM`. Match the ORM and Vert.x versions in the published Reactive POM. Run `python3 GuicedEE/bom/tools/dependency-audit.py --out target/version-update-YYYY-MM-DD` from DevelopmentSuite and compare the frozen Apache Maven plugin properties with the pre-refresh POM. The release-candidate exception applies to this migration. [December refresh report](https://github.com/GuicedEE/BOM/blob/50fd98942a2412f243dc2a3df3e085613425440f/DEPENDENCY-REFRESH-2026-12-02.md)

## Core Concept

Extend `DatabaseModule`, point it at a `persistence.xml` unit, and the module wires a `Mutiny.SessionFactory` into Guice — fully reactive, annotation-driven, with built-in support for PostgreSQL, MySQL, SQL Server, Oracle, and DB2.

## Required Flow

1. Add `com.guicedee:persistence` dependency.
2. Create a `persistence.xml` with `ReactivePersistenceProvider`:
   ```xml
   <persistence xmlns="https://jakarta.ee/xml/ns/persistence" version="3.0">
     <persistence-unit name="mydb">
       <provider>org.hibernate.reactive.provider.ReactivePersistenceProvider</provider>
       <class>com.example.entities.User</class>
       <properties>
         <property name="jakarta.persistence.jdbc.url"
                   value="${DB_URL:jdbc:postgresql://localhost:5432/mydb}"/>
         <property name="jakarta.persistence.jdbc.user" value="${DB_USER:postgres}"/>
         <property name="jakarta.persistence.jdbc.password" value="${DB_PASSWORD:secret}"/>
         <property name="hibernate.hbm2ddl.auto" value="update"/>
       </properties>
     </persistence-unit>
   </persistence>
   ```
3. Create a `DatabaseModule` subclass:
   ```java
   public class MyDatabaseModule extends DatabaseModule<MyDatabaseModule> {
       @Override
       protected String getPersistenceUnitName() { return "mydb"; }

       @Override
       protected ConnectionBaseInfo getConnectionBaseInfo(
               PersistenceUnitDescriptor unit, Properties properties) {
           return ConnectionBaseInfoFactory.createConnectionBaseInfo("postgresql");
       }
   }
   ```
4. Register via JPMS:
   ```java
   module my.app {
       requires com.guicedee.persistence;
       provides com.guicedee.client.services.lifecycle.IGuiceModule
           with my.app.MyDatabaseModule;
       provides com.guicedee.client.services.lifecycle.IGuicePostStartup
           with my.app.MyDatabaseModule;
       provides com.guicedee.client.services.lifecycle.IGuicePreDestroy
           with my.app.MyDatabaseModule;
   }
   ```
   Add the same provider to each corresponding `META-INF/services/<SPI>` file for classpath launches. Do not self-register by calling service-loader accessors from the constructor; that can recursively instantiate the provider.
5. Inject `Mutiny.SessionFactory` and use reactive sessions:
   ```java
   @Inject
   private Mutiny.SessionFactory sessionFactory;

   public Uni<User> createUser(String name) {
       User user = new User();
       user.setName(name);
       return sessionFactory.withTransaction(session ->
           session.persist(user).replaceWith(user));
   }
   ```

## Hibernate Reactive repositories with Jakarta Data

For repository-based reads, use Hibernate Processor to generate the Jakarta Data implementation and static metamodel. Keep the named Guice-managed `Mutiny.SessionFactory` as the session owner. Use the existing transaction pattern above for stateful writes.

1. Map the entity in the correct persistence unit. With `exclude-unlisted-classes`, list its fully qualified class name in `persistence.xml`.
2. Add `jakarta.data:jakarta.data-api` and `requires jakarta.data;` in the consuming module. Configure `org.hibernate.orm:hibernate-processor` at the ORM version (`${maven.hibernate.version}`) on the annotation processor path. Append `org.hibernate.processor.HibernateProcessor` alongside existing processors such as Lombok. For test fixtures, scope the API, processor and JPMS options to test compilation and execution.
3. Declare a Jakarta Data `@Repository` interface with a Hibernate Reactive stateless session accessor and `@Find` methods returning Mutiny `Uni`. Use `jakarta.data` for Limit, Sort and Order, and `jakarta.data.page` for page types.

```java
@Repository
public interface ItemRepository {
    Mutiny.StatelessSession session();

    @Find
    Uni<List<RepositoryItem>> limited(Limit limit, Sort<RepositoryItem> sort);

    @Find
    Uni<Page<RepositoryItem>> offset(PageRequest page, Order<RepositoryItem> order);

    @Find
    Uni<CursoredPage<RepositoryItem>> keyed(PageRequest page, Order<RepositoryItem> order);
}
```

4. Construct the generated `_ItemRepository` inside `withStatelessSession`. Return the composed `Uni` to the caller. Keep each repository within its session, avoid blocking the Vert.x event loop, and let Hibernate generate both underscore-prefixed classes. This pattern needs no CDI container.

```java
Order<RepositoryItem> order = Order.by(_RepositoryItem.score.desc(), _RepositoryItem.id.asc());
Uni<List<RepositoryItem>> top = factory.withStatelessSession(session ->
        new _ItemRepository(session).limited(Limit.of(2), _RepositoryItem.id.desc()));
Uni<Page<RepositoryItem>> second = factory.withStatelessSession(session ->
        new _ItemRepository(session).offset(PageRequest.ofPage(2, 2, true), order));
Uni<CursoredPage<RepositoryItem>> first = factory.withStatelessSession(session ->
        new _ItemRepository(session).keyed(PageRequest.ofSize(2), order));
```

Use the generated `_RepositoryItem` attributes for type-safe dynamic sorts. Offset page numbers start at one. Request totals only when needed. For key-based paging, end the order with a unique key to break ties. Keep filters and order unchanged and pass the returned `nextPageRequest()` or `previousPageRequest()` to `keyed` after checking `hasNext()` or `hasPrevious()`. Never reconstruct a cursor from a page number.

For the Guiced ORM wrapper used by the [tested Maven configuration](https://github.com/GuicedEE/GuicedVertxPersistence/blob/74e1994275f7de0395c07666b310c2d3b591c0db/pom.xml), generated sorting code needs `--add-reads org.hibernate.orm.core=jakarta.data` and `--add-exports org.hibernate.orm.core/org.hibernate.query.restriction=guiced.persistence.test` at compile and runtime. Use the consuming module name and check the wrapper descriptor before adding these options elsewhere.

Verify with Docker and PostgreSQL 17 from `GuicedEE/persistence` using `mvn test "-Dtest=PostgresContainerResetTest#repositoryPages"`. The [end-to-end test](https://github.com/GuicedEE/GuicedVertxPersistence/blob/74e1994275f7de0395c07666b310c2d3b591c0db/src/test/java/com/guicedee/persistence/test/PostgresContainerResetTest.java) checks limiting, offset totals, tied scores, a higher-ranked insert between cursor requests, a partial final page and reverse traversal. The H2 wire fixture misreports numeric paging parameter types.

## ORM 8 persistence units

For units that set `<validation-mode>NONE</validation-mode>` and previously excluded Bean Validation constraints from generated DDL, also set `hibernate.tooling.schema.apply_validation_constraints=disabled`. For the standard root-only JPA lock scope, use `jakarta.persistence.lock.scope=NORMAL`.

The Guiced ORM wrapper registers `org.hibernate.boot.scan.spi.ScanningProvider` for managed-class and mapping-resource discovery. In a native executable, `JtaPersistService` defaults `hibernate.accessor.strategy` to `reflection`. An explicit persistence-unit property takes precedence over the JVM system property, which takes precedence over the native default. On the JVM, Hibernate keeps its configured accessor strategy. Verify native writes by committing the transaction and reading the row back through an independent PostgreSQL connection. After a wrapper upgrade, exercise Activity Master's enterprise bootstrap with collection mappings. For native metadata or accessor changes, run both `EntityAssist/native-image` and `ActivityMaster/native-image` against PostgreSQL.

## Startup Flow

```
IGuiceContext.instance().inject()
 └─ IGuiceModule hooks
     └─ MyDatabaseModule (extends DatabaseModule)
         ├─ Parse persistence.xml
         ├─ IPropertiesEntityManagerReader SPIs (env var resolution, DB-specific props)
         ├─ IPropertiesConnectionInfoReader SPIs
         ├─ ConnectionBaseInfo.toPooledDatasource() (Vert.x SQL pool init)
         └─ JtaPersistModule
             ├─ bind PersistService @Named("mydb")
             └─ bind Mutiny.SessionFactory @Named("mydb") + default
 └─ IGuicePostStartup hooks
     └─ DatabaseModule.postLoad()
         └─ PersistService.start() (creates EntityManagerFactory on Vert.x context)
 └─ IGuicePreDestroy hooks
     └─ DatabaseModule.onDestroy()
         └─ PersistService.stop()
```

## @EntityManager Annotation

| Attribute | Default | Purpose |
|---|---|---|
| `value` | `""` | Persistence unit name (maps to `persistence.xml`) |
| `allClasses` | `true` | Include all entity classes or only the annotated package |
| `defaultEm` | `true` | Mark as the default `SessionFactory` binding |

Apply at class level (on `DatabaseModule` subclasses) or package level (`package-info.java`) to scope entities to specific persistence units.

## Multiple Persistence Units

Bind multiple `DatabaseModule` subclasses with distinct `@Named` qualifiers. One should be marked as the default with `defaultEm = true`:

```java
@Inject @Named("orders")
private Mutiny.SessionFactory ordersFactory;

@Inject @Named("users")
private Mutiny.SessionFactory usersFactory;
```

## Supported Databases

Built-in `ConnectionBaseInfo` implementations:
- `postgresql` — PostgreSQL via Vert.x PG Client
- `mysql` — MySQL via Vert.x MySQL Client
- `sqlserver` — SQL Server via Vert.x MSSQL Client
- `oracle` — Oracle via Vert.x Oracle Client
- `db2` — DB2 via Vert.x DB2 Client. Reactive 5.1.0.CR3 lacks the DB2 schema information extractor, so the Guiced DB2 integration test is disabled.

## Environment Variable Resolution

`${VAR_NAME}` placeholders in `persistence.xml` properties are resolved from system properties or environment variables. Default values supported with `${VAR_NAME:default}` syntax.

## Session, pool, and shutdown ownership

`VertxPersistenceModule.getSqlClientByEntityManager(name)` resolves the named persistence unit's pool; an unknown unit does not authorize falling back to a different database. Session and transaction ownership remains with the caller's composed reactive operation. ActivityMaster consumers additionally use its stateless/FSDM contracts rather than assuming this generic stateful example applies to them.

`DatabaseModule.shutdownSortOrder()` closes persistence resources before Vert.x (`MAX_VALUE - 1000`). The module implements startup and destroy hooks as well as `IGuiceModule`: register the hooks used by the application, in both service mechanisms. Validate partial startup and repeated cleanup against `PersistenceLifecycleTest`; do not equate compilation with a database transaction or schema-migration test.

## Module requirements

- Always use `ReactivePersistenceProvider` — standard JPA providers are not supported.
- `persistence.xml` must exist in `META-INF/`.
- DatabaseModule subclass must be registered as an `IGuiceModule` SPI.
- Entity packages must `opens` to `tools.jackson.databind` and `org.hibernate.orm.core`.
- Module must `requires com.guicedee.persistence;`.
- SPI implementations must be dual-registered for tests to find services (`module-info.java` + `META-INF/services/`).
