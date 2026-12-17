---
name: guicedee-cdi
description: "Bridge Jakarta CDI annotations, scopes, BeanManager lookups, and CDI libraries into Guiced's Guice container."
metadata:
  short-description: Jakarta CDI annotation bridge for Guiced / Guice
---

# Guiced CDI

Lightweight Jakarta CDI bridge for Guiced applications.

## Core Concept

Maps CDI annotations (`@Inject`, `@Named`, `@ApplicationScoped`, `@Qualifier`) to their Guice equivalents, provides a `BeanManager` adapter backed by the Guice injector, and registers itself as the Jakarta `CDIProvider` — so CDI-annotated code runs seamlessly inside a Guice-managed container.

## Required Flow

1. Add `com.guicedee:cdi` dependency.
2. Annotate your classes with standard Jakarta CDI annotations:
   ```java
   @jakarta.enterprise.context.ApplicationScoped
   public class GreetingService {
       public String greet(String name) {
           return "Hello, " + name + "!";
       }
   }
   ```
3. Inject anywhere via `@Inject`:
   ```java
   public class WelcomeResource {
       @jakarta.inject.Inject
       private GreetingService greeter;
   }
   ```
4. Configure `module-info.java`:
   ```java
   module my.app {
       requires com.guicedee.cdi;
   }
   ```
5. Bootstrap Guiced — CDI module loads automatically:
   ```java
   IGuiceContext.registerModule(Main.class);
   IGuiceContext.instance().inject();
   ```

## Annotation Mapping

| CDI Annotation | Guice Equivalent |
|---|---|
| `@jakarta.inject.Inject` | `@com.google.inject.Inject` |
| `@jakarta.inject.Named` | `Names.named()` |
| `@jakarta.inject.Singleton` | Guice `SINGLETON` scope |
| `@jakarta.enterprise.context.ApplicationScoped` | Alterable CDI context backed by Guice singleton providers |
| `@jakarta.enterprise.context.RequestScoped` | Active Guiced call on the current Vert.x context |
| `@jakarta.inject.Qualifier` | Guice binding annotation |

## Constructor interception

For a scoped CDI bean, put a direct interceptor binding on the bean or its injectable constructor. Give the matching interceptor `@Interceptor`, `@Priority`, and an `@AroundConstruct` callback taking `InvocationContext`. The Guiced CDI module discovers priority-enabled interceptors in the selected modules or from `IGuiceDiscovery.classes()`. List both bean and interceptor for SPI-only deployments. Open packages with non-public callbacks to `com.guicedee.cdi`.

Constructor bindings take precedence over the same binding on the class. Callbacks run by ascending priority, with inherited callbacks on an interceptor running superclass first. Use `setParameters(...)` to replace arguments and `proceed()` to run the constructor. Inspect `getTarget()` after it returns. Guice then performs member injection. The Guice fork exposes the neutral registration hook as `TypeEncounter.bindConstructorInterceptor(Constructor, ConstructorInterceptor)`.

## Producers and method interception

Register a managed producer owner in the module scan or `IGuiceDiscovery.classes()`. Its `@Produces` methods and fields supply the declared type and up to one Guice qualifier. A dependent declaring bean is released after the method returns or the field is read. Guice resolves the owner and producer arguments when an injection site requests the value. Open non-public producers to `com.guicedee.cdi`.

For automatic business-method interception, apply a binding to the class or an overridable method and put the binding and `@Priority` on the `@Interceptor`. Guice AOP invokes its `@AroundInvoke` callback. Each target uses the same interceptor instance for construction and later method calls.

Use `BeanContainer.resolveInterceptors(phase, bindings)` for priority-ordered lookup over the discovered interceptors. Stereotypes and composed interceptor bindings contribute to the same matching rules used during invocation. A non-repeatable binding with conflicting member values on a discovered bean class fails deployment.

A managed bean or its superclass may declare a target callback with `@AroundInvoke Object method(InvocationContext call) throws Exception`. Register the concrete bean for discovery. Target callbacks run after matching external interceptors in superclass-to-subclass order and can also intercept a bean with no binding. A Java override suppresses the ancestor callback. Discovered external and target callbacks share the business invocation context.

Use `@TransientReference` on a constructor, initializer, or producer parameter when the dependent argument should be destroyed at invocation completion. Ordinary dependent arguments follow the lifetime of the receiving bean or product.

## Observer and disposer invocation

Register the managed declaring class in the application module scan or SPI index. Use `BeanContainer.getEvent().select(...).fire(...)` for synchronous observers. Place the product qualifier on the `@Disposes` parameter of a method on the producer’s bean class. Guiced injects the remaining arguments and releases dependents when the callback finishes. Open non-public callback packages to `com.guicedee.cdi`.

## Lifecycle interception

Use a zero-argument `@PostConstruct` or `@PreDestroy` method on the discovered bean. A class-level binding can attach a priority-enabled lifecycle interceptor with an `InvocationContext` parameter. Initialization runs after member injection. The Guiced `IGuicePreDestroy` service drains the injector's remaining destruction callbacks at shutdown. Explicit CDI destruction consumes the same registration. After the owner’s callback, Guice-provisioned dependents and dependent instances acquired through an injected `Instance<T>` are released recursively.

## Explicit method interception

For an interceptor outside automatic discovery, bind the pair in your Guice module.

```java
CdiAroundInvoke.bind(binder(), OrderService.class, AuditInterceptor.class);
```

Give the interceptor `@Interceptor`, its required interceptor binding annotations, and one directly declared, accessible, non-static `@AroundInvoke` method returning `Object` and taking `jakarta.interceptor.InvocationContext`. Call `context.proceed()` to run the intercepted method. A method-level binding overrides the same binding on the bean class. Matching ignores members marked `@Nonbinding`. Use an injectable Guice-managed bean with methods Guice AOP can intercept.

## CDI Provider Chain

```java
CDI.current()
 → JakartaCDIProvider.getCDI()
   → GuicedCDI.select(Class<T>)
     → Instance.get() resolves the selected CDI or explicit Guice binding
```

## BeanManager

The `GuiceCDIBeanManager` provides a simplified bean lookup API:

```java
@Inject
private GuiceCDIBeanManager beanManager;

MyService svc = beanManager.getBean(MyService.class);
MyService svc = beanManager.getBean(MyService.class, "primary"); // @Named
boolean exists = beanManager.containsBean(MyService.class);
```

## SPI Providers

| SPI | Purpose |
|---|---|
| `BindScopeProvision` | Binds singleton, application, dependent and request scopes |
| `InjectionPointProvision` | `@Inject`, `@Named`, `@PostConstruct` detection |
| `BindingAnnotationsProvision` | `@Qualifier` as binding annotation |
| `NamedAnnotationProvision` | `jakarta.inject.Named` → `Names.named()` |
| `InjectorAnnotationsProvision` | `jakarta.inject.Inject` recognition |

## Scope boundaries

The built-in `BindScopeProvision` binds Jakarta `@Singleton` to Guice's singleton scope. For `@ApplicationScoped`, inject a client proxy and call its business methods to access the injector's current singleton target. Use `AlterableContext.destroy(bean)` to destroy the target. The same reference resolves the replacement on the next call. The application context closes at Guiced shutdown. The same SPI maps `@RequestScoped` to Guiced's `CallScoper`. Enter the call on a Vert.x context and exit in a finally block. Nested calls share request values until the final exit. CDI supplies the alterable request context and runs destruction through the existing call-exit SPI. Inject the request-scoped client proxy into a longer-lived bean and access state through methods. Guice AOP forwards class methods to the active target. A held proxy resolves a fresh target after destruction. Use a non-private zero-argument constructor and overridable methods for class references. Custom scopes need an actual `Scope` binding and application-owned entry/exit.

The shaded Guice implementation supports a scope annotation on an injected constructor parameter or field. This wraps the existing binding scope and caches by consuming injection group, scope annotation, and dependency key. Method-injection and provider-method parameters do not have this local-scope behavior. Register custom scope meta-annotations through `ScopeAnnotationProvider` and concrete scope bindings through `BindScopeProvider`; a meta-annotation alone is insufficient.

## Module requirements

- Module must `requires com.guicedee.cdi;`.
- The CDI module is loaded automatically — no `provides` needed in your application module.
- Injection packages must `opens` to `com.google.guice`.


