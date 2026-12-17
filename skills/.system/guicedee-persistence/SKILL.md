---
name: guicedee-persistence
description: "Configure Guiced DatabaseModule, Hibernate Reactive session factories, persistence units, and multiple databases."
metadata:
  short-description: Reactive JPA persistence with Hibernate Reactive inside Guiced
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
