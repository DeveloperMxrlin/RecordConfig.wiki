# Sources & ConfigLoader

`ConfigLoader` executes the configuration loading pipeline for a target class or record using configured `Source` inputs and a `RecordConfigFactory`.

---

## Adding Sources

Create a loader via `factory.newLoader()` and register sources with fluent methods. Most `from*` methods have both a default overload (assigning the next sequential priority) and an explicit `int priority` overload.

| Method | Accepts | Behavior & Notes |
| :--- | :--- | :--- |
| `fromFile(File[, priority])` | `File` | Converts `file.toPath()` and adds it as a `Source`. Records setup error `12` if `file` is `null`. |
| `fromResource(String[, priority])` | Resource path | Resolves via `ConfigLoader.class.getResource(resource)`. Records error `13` if null/blank and error `14` if not found. |
| `fromClasspath(String[, priority])` | Classpath path | Strips a leading `/` and resolves via the context class loader (or `ConfigLoader`'s class loader). Records error `15` if null/blank and error `16` if not found. |
| `fromSource(URL[, priority])` | `URL` | Converts `url.toURI()` to a `Path`. Records error `11` if `url` is `null` and error `110` on `URISyntaxException`. |
| `fromSource([priority, ]String, String...)` | Path segments | Builds `Path.of(path, more)`. Records error `17` if `path` is `null`. |
| `fromSource(Path[, priority])` | `Path` | Wraps the path in a `Source`. Records error `18` if `path` is `null`. |
| `fromSource(Source)` | `Source` | Adds a `Source` directly. Records error `10` if `source` is `null`. |

Use `loader.getSources()` to inspect an unmodifiable copy of the registered `Source` list.

### How `Source` Works

* Each `Source` holds a `Path`, an `int priority`, and lazily cached lowercase `fileExt` (derived from the file name after the last `.`).
* `Source#getStream()` opens an `InputStream` via `Files.newInputStream(path)` and returns a `Result<InputStream>` (error `1` if `path` is `null`, or error `101` with exception if `IOException` occurs).

---

## Priorities & Merging

* **Default priority:** When no `priority` argument is passed, `nextPriority()` assigns `sources.size() + 1` (1, 2, 3, ... in registration order).
* **Explicit priority:** Pass an explicit `int priority` to control ordering regardless of registration order.
* **Merge order:** `ConfigLoader` sorts parsed source trees in ascending order of `source.getPriority()` (`Comparator.comparingInt(Source::getPriority)`).
* **Node merging:**
  * Two `ObjectNode`s under the same key are merged recursively.
  * Otherwise, later/higher-priority values overwrite earlier ones on the same key (`target.put(key, incoming)`).
  * Missing target paths are expanded with `null` `ValueNode`s before validation so validators can run on absent fields.

---

## Loading: `load(...)` vs. `loadResult(...)`

`ConfigLoader` exposes two loading methods:

* **`<T> T load(Class<T> toCreate)`:** Calls `loadResult(toCreate)` and returns `result.getResult()` (which may be `null` if loading aborted early or threw via `ErrorHandler.THROW`).
* **`<T> Result<T> loadResult(Class<T> toCreate)`:** Runs the full pipeline (`Setup` -> `Parsing` -> `Validation` -> `Instantiation`) and returns a `Result<T>` containing both the instantiated target object (if produced) and all collected `Error` entries.

```java
Result<ServerConfig> result = RecordConfigFactory.getDefaultFactory()
        .newLoader()
        .fromResource("/defaults.yml", 1)
        .fromFile(Path.of("local.yml").toFile(), 2)
        .loadResult(ServerConfig.class);

if (result.hadErrors()) {
    result.getErrors().forEach(err ->
            System.err.println(err.getCode() + ": " + err.getMessage()));
}

ServerConfig config = result.getResult();