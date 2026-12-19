---
name: guicedee-native-image
description: Build or troubleshoot Guiced GraalVM Native Image executables, explicit SPI discovery, GuiceNativeFeature, reflection metadata and ahead-of-time interceptor registration.
---

# Guiced Native Image

## Establish the application baseline

Inspect the application entry point, BOM, module-info.java, wrapper, generated native guide and existing build profile. Run the JVM tests first. Match the GraalVM JDK to the project release and check `native-image --version` and the platform C toolchain. Keep `com.guicedee:native-image` optional for JVM consumers and align its version with Guiced.

## Close discovery at build time

1. Enable `--features=com.guicedee.nativeimage.GuiceNativeFeature` once in the native build. Use SPI discovery. Implement `com.guicedee.client.services.IGuiceDiscovery` to enumerate application classes that scanning previously found.
2. Implement `com.guicedee.nativeimage.GuiceNativeConfiguration`. In `configure(GuiceNativeRegistration registration)`, register reflective types and the union of methods matched by runtime interceptor bindings. For example, when every submit overload is intercepted:

```java
registration.reflect(OrderService.class, OrderRequest.class);
registration.intercept(OrderService.class, method -> method.getName().equals("submit"));
```

3. Add `requires com.guicedee.nativeimage;` and JPMS `provides ... with ...;` declarations for both SPIs. Also add each provider's fully qualified class name to `META-INF/services/<fully-qualified-interface>`. Inspect the packaged JAR for both descriptors and service files.
4. Keep providers metadata-only. Construct the injector, clients and scoped objects at runtime. Keep environment and credential reads out of image analysis. Add resource, proxy and serialization metadata only for exercised paths under `META-INF/native-image/<group>/<artifact>/`.

## Verify the executable

Run the project's native task or profile after confirming it exists. Launch the produced binary with runtime configuration. Assert injection, scope reuse, interceptor side effects, an application operation and shutdown. Test a second configuration when values could be frozen into the image.

For missing providers check packaged SPI resources and module resolution first. For an unregistered selection compare the failing method signature and matcher to the build registration. Preserve interception. Report JVM tests, image creation and binary execution separately.
