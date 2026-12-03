# Classpath Scanning

Detailed reference for configuring the ClassGraph-based classpath scanner via SPI interfaces and `GuiceConfig`.

## Scanner SPI Interfaces

All scanner SPIs are discovered via `ServiceLoader` / JPMS `provides`. Implement, register in both `module-info.java` and `META-INF/services/`.

### Module & JAR filtering

| SPI Interface | Method | Purpose |
|---|---|---|
| `IGuiceScanModuleInclusions` | `includeModules()` | Modules to **include** in scanning |
| `IGuiceScanModuleExclusions` | `excludeModules()` | Modules to **exclude** from scanning |
| `IGuiceScanJarInclusions` | `includeJars()` | JAR filenames to **include** |
| `IGuiceScanJarExclusions` | `excludeJars()` | JAR filenames to **exclude** |

```java
public class MyExclusions implements IGuiceScanModuleExclusions<MyExclusions> {
    @Override
    public Set<String> excludeModules() {
        return Set.of("java.sql", "jdk.crypto.ec");
    }
}
```

### Package & path filtering

| SPI Interface | Method | Purpose |
|---|---|---|
| `IPackageContentsScanner` | `searchFor()` | Packages to **include** |
| `IPackageRejectListScanner` | `exclude()` | Packages to **exclude** |
| `IPathContentsScanner` | `searchFor()` | Resource paths to **include** |
| `IPathContentsRejectListScanner` | `searchFor()` | Resource paths to **exclude** |

### File content scanners

Fire during the ClassGraph scan to process matched resources inline:

| SPI Interface | Method | Match by |
|---|---|---|
| `IFileContentsScanner` | `onMatch()` | Exact file name (`Map<String, ByteArrayConsumer>`) |
| `IFileContentsPatternScanner` | `onMatch()` | Regex pattern (`Map<Pattern, ByteArrayConsumer>`) |

```java
public class ChangelogScanner implements IFileContentsScanner {
    @Override
    public Map<String, ResourceList.ByteArrayConsumer> onMatch() {
        return Map.of("changelog.xml", (resource, bytes) -> {
            // process matched resource
        });
    }
}
```

## `GuiceConfig` Options

Configure via an `IGuiceConfigurator` SPI implementation:

```java
public class MyConfig implements IGuiceConfigurator<MyConfig> {
    @Override
    public IGuiceConfig<?> configure(IGuiceConfig<?> config) {
        config.setAnnotationScanning(true);
        config.setFieldScanning(true);
        config.setIncludePackages(true);
        return config;
    }
}
```

| Setter | Default | Effect |
|---|---|---|
| `setFieldScanning(true)` | `false` | Enable field-level scanning |
| `setAnnotationScanning(true)` | `false` | Enable annotation scanning |
| `setMethodInfo(true)` | `false` | Include method metadata |
| `setIgnoreFieldVisibility(true)` | `false` | Scan non-public fields |
| `setIgnoreMethodVisibility(true)` | `false` | Scan non-public methods |
| `setIgnoreClassVisibility(true)` | `false` | Scan non-public classes |
| `setIncludePackages(true)` | `false` | Whitelist-only package scanning |
| `setPathScanning(true)` | `false` | Enable resource path scanning |
| `setClasspathScanning(true)` | `false` | Enable classpath scanning |
| `setExcludeModulesAndJars(true)` | `false` | Apply module/JAR exclusion lists |
| `setIncludeModuleAndJars(true)` | `false` | Apply module/JAR inclusion lists |
| `setExcludePackages(true)` | `false` | Apply package exclusion lists |
| `setVerbose(true)` | `false` | Verbose ClassGraph output |

## Choosing discovery sources

In an executable that depends on `inject`, register class anchors during startup preparation:

```java
GuiceApplication.run(() -> {
    IGuiceContext.registerModule(Main.class);
    IGuiceContext.registerModule(OrdersModule.class);
});
```

A class anchor preserves its module layer or exact classpath directory/JAR. Include companion sources that own entities, routes, package annotations or resources consumed during discovery.

| `GUICEDEE_SCAN_SCOPE` | Sources |
|---|---|
| `registered` (default) | Registered roots and enabled inclusion providers. With no populated, enabled boundary, broad discovery is available. |
| `application` | Adds the executing named module and inclusion providers. Supply a class anchor for classpath and embedded launchers. |
| `all` | Scans detected sources and explicit roots. Package/path filters and safe exclusions still apply. |

Use `GUICEDEE_DISCOVERY_MODE=spi` to bypass ClassGraph for extensions that support explicit registrations. In scan mode, source selection and metadata collection are separate. When a launcher needs annotation, method or field metadata, enable the corresponding `GuiceConfig` flags before the first `inject()`. Excluding a source from ClassGraph still allows ordinary class loading, injection and service loading. [Scan scope](https://github.com/GuicedEE/GuicedInjection/blob/master/SCAN_SCOPE.md) · [Scan exclusions](https://github.com/GuicedEE/GuicedInjection/blob/master/SCAN_EXCLUSIONS.md)

## Persisting the Scan Graph (skip scanning on later boots)

ClassGraph can serialise a completed scan and rebuild it, so subsequent boots can
**skip the scan** entirely:

- **Save:** `String json = IGuiceContext.instance().getScanResult().toJSON();` after
  `inject()` (the scan completes synchronously inside `inject()`).
- **Reuse:** before `inject()`, deserialise and install it, then disable scanning so
  the engine doesn't re-scan and overwrite it:

```java
ScanResult cached = ScanResult.fromJSON(Files.readString(graphFile));
GuiceContext.instance().setScanResult(cached);                 // concrete GuiceContext
IGuiceContext.instance().getConfig()
    .setClasspathScanning(false).setPathScanning(false);       // skip loadScanner()
IGuiceContext.instance().inject();                             // reuses the cached graph
```

Because `loadScanner()` only runs when `classpathScanning || pathScanning` is true at
the `inject()` check, pre-installing the `ScanResult` **and** clearing those flags makes
`getScanResult()` return the cached graph with no live scan. Requires
`requires com.guicedee.guicedinjection;` (for `GuiceContext.setScanResult`) and
`requires io.github.classgraph;`. Gate the write behind a flag and only read when the
file exists. The serialised graph must come from a scan with class/annotation info
enabled (see above), or the rebuilt result won't answer annotation queries.

## Default Exclusions

`GuiceDefaultModuleExclusions` ships with a large exclusion list covering JDK internal modules, common library modules (Guice, Jackson, Hibernate, Hazelcast, Log4j, etc.), and framework modules. These are applied by default and rarely need modification.

## Using the Scan Result

The `ScanResult` is injectable:

```java
@Inject
private ScanResult scanResult;
```

Or accessed via:

```java
IGuiceContext.instance().getScanResult()
    .getClassesWithAnnotation(MyAnnotation.class);
```

