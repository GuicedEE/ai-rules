---
name: guicedee-rest
description: "Build Guiced Jakarta REST endpoints with parameter binding, content negotiation, Guice resources, and Vert.x routing."
metadata:
  short-description: Jakarta REST (JAX-RS) services on Vert.x inside Guiced
---

# Guiced REST

Lightweight Jakarta REST (JAX-RS) adapter for Vert.x 5 with full Guiced integration.

## Core Concept

Annotate your classes with standard `@Path`, `@GET`, `@POST`, etc. — resources are discovered at startup via ClassGraph or explicit SPI registrations and registered on the Vert.x `Router` automatically. Resource instances are created through Guice, so `@Inject` works everywhere.

## Required Flow

1. Add `com.guicedee:rest` dependency (pulls in `web` transitively).
2. Configure `module-info.java`:
   ```java
   module my.app {
       requires com.guicedee.rest;
       opens my.app.resources to com.google.guice, com.guicedee.rest;
       opens my.app.dto to tools.jackson.databind;
   }
   ```
3. Create resource classes with Jakarta REST annotations:
   ```java
   @Path("/users")
   public class UserResource {
       @Inject
       private UserService userService;

       @GET
       @Produces(MediaType.APPLICATION_JSON)
       public Uni<List<User>> listUsers() {
           return userService.findAll();
       }

       @POST
       @Consumes(MediaType.APPLICATION_JSON)
       @Produces(MediaType.APPLICATION_JSON)
       public Uni<User> createUser(CreateUserRequest request) {
           return userService.create(request);
       }

       @GET
       @Path("/{id}")
       public Uni<User> getUser(@PathParam("id") Long id) {
           return userService.findById(id);
       }
   }
   ```
4. Bootstrap Guiced — routes are registered automatically:
   ```java
   IGuiceContext.registerModule(Main.class);
   IGuiceContext.instance().getConfig()
       .setClasspathScanning(true).setAnnotationScanning(true)
       .setMethodInfo(true).setFieldInfo(true);
   IGuiceContext.instance().inject();
   ```
   Observe `getLoadingFinished()` before probing routes. Executable mains can use `GuiceApplication.run(...)` from `inject` to own startup failure and process exit.

In `GUICEDEE_DISCOVERY_MODE=spi`, list every concrete top-level resource and application path class in `IGuiceDiscovery.classes()`. Register the provider with JPMS `provides` and in `META-INF/services/com.guicedee.client.services.IGuiceDiscovery`. A package registration supplies package annotations only. Include telemetry configuration classes when used.

## Supported Annotations

### HTTP Methods
`@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH`, `@HEAD`, `@OPTIONS`

### Parameter Binding
`@PathParam`, `@QueryParam`, `@HeaderParam`, `@CookieParam`, `@FormParam`, `@MatrixParam`, `@BeanParam`

For an absent input, `@DefaultValue` takes precedence. Otherwise primitives receive Java defaults and reference parameters receive null. Present malformed inputs still fail conversion.

### Content Negotiation
`@Produces`, `@Consumes`

A method's `@Consumes` overrides the class value. After authorization, an incompatible nonempty entity receives HTTP 415 before conversion or invocation. Missing Content-Type on an entity means `application/octet-stream`. A bodyless request passes this check. Give methods distinct routes when the same HTTP verb would otherwise share a path.

## Startup Flow

```
IGuiceContext.instance().inject()
 └─ OperationRegistry discovers @Path resources through the configured discovery mode
 └─ Routes mapped to Vert.x Router
 └─ Resource instances obtained from Guice injector
```

## Return Types

Methods can return:
- Plain objects (serialized to JSON via the Guiced **Jackson 3** `DefaultObjectMapper`)
- `Uni<T>` for reactive composition
- `Future<T>` for Vert.x futures
- `void` for fire-and-forget operations

> Response bodies are serialized by `ResponseHandler` using the shared `DefaultObjectMapper`
> (`tools.jackson.databind`), not Vert.x's built-in codec. Jackson **annotations** remain on
> `com.fasterxml.jackson.annotation` (2.x), so `@JsonProperty`, `@JsonInclude`,
> `@JsonAutoDetect`, `@JsonIdentityInfo`, and reference annotations work unchanged.

## Automatic telemetry

When `com.guicedee.telemetry` is present, the REST router automatically creates a `SERVER` span for each endpoint, extracts W3C request context, keeps the span current across the reactive `Uni` subscription, and ends it when the HTTP response completes. Endpoint authors do not need to add `@Trace` for the HTTP boundary. Resource and service methods may still use `@Trace` for separate internal spans.

## Non-Negotiable Constraints

- Resource classes must be in packages opened to `com.google.guice` and `com.guicedee.rest`.
- DTO packages must `opens` to `tools.jackson.databind`.
- Module must `requires com.guicedee.rest;`.
- The `web` module is included transitively — do not create `HttpServer` manually.
- SPI implementations must be dual-registered (`module-info.java` + `META-INF/services/`).
