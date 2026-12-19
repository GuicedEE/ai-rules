---
name: guicedee-jlink
description: Create, shrink or troubleshoot Guiced jlink runtime images with Maven or Gradle, JPMS module paths, service providers, launchers and container packaging.
---

# Guiced jlink

## Inspect the actual distribution

Read JLINK.md, the wrapper and build files. Identify the application module, main class, provider modules, target OS and architecture. Use a matching full JDK with jmods. Confirm `java -version` and `jlink --version`. Build on the target platform or its matching build container.

For App Builder projects choose the applicable layout:

| Build | Command from root | Image |
| --- | --- | --- |
| Maven app and JLink reactor | `./mvnw clean package` | `JLink/target/maven-jlink/default` |
| Gradle | `./gradlew clean jlink` | `build/jlink-image` |

Use the configured output for custom builds such as ModiTect. Keep Maven reactor dependencies and Gradle runtime modules aligned with the Guiced BOM.

## Resolve the complete graph

Capture the exact generated module path including staged dependencies. Validate it with `java --module-path "$MP" --validate-modules`. Use the platform path separator. Inspect suspect JARs with `jar --describe-module --file file.jar`. Resolve duplicate modules and split packages at dependency selection. Prefer upstream named modules. Use guicedee-jpms-shade for automatic modules needing an explicit descriptor.

Check `requires`, qualified `opens`, `uses` and `provides`. Include configured provider roots or bind services. Static jdeps output can miss SPI and reflective use. To reproduce a link failure use the same path and root modules as the plugin, with a fresh output directory:

```sh
jlink --module-path "$MP" --add-modules "$ROOTS" --bind-services \
  --launcher "service=$APP_MODULE/$MAIN_CLASS" --output "$IMAGE"
"$IMAGE/bin/java" --list-modules
"$IMAGE/bin/service"
```

## Prove the result

Run the generated launcher or the image's own java with `-m module/main.Class` outside the build tree. Exercise discovery, an injected service and the selected transport, then verify shutdown. For containers copy the full image preserving launch permissions and test on the final base image. Record module list, size and smoke results before and after trimming.
