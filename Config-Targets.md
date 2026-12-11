# Getting Started & Config Targets

This guide explains how to structure target **records** and **classes**, control which fields or record components `recordconfig` scans, and attach validation and default annotations.

---

## Target Types: Records vs. Classes

`recordconfig` can instantiate both Java `record`s and standard classes:

* **Records:** Mapped by record component name and instantiated via the canonical constructor. Annotations can be placed on record components (`@Target({ElementType.RECORD_COMPONENT, ElementType.FIELD})`).
* **Standard classes:** Inspected via declared instance fields (`private`, `public`, `protected`, or package-private). Static and synthetic fields are skipped automatically.

### Example: Config Record

```java
import mxrlin.config.validation.Default;
import mxrlin.config.validation.NotBlank;
import mxrlin.config.validation.OneOf;
import mxrlin.config.validation.Range;
import mxrlin.config.validation.Required;

public record ServerConfig(
        @Required @NotBlank String host,
        @Default("8080") @Range(min = 1, max = 65535) int port,
        @Default("INFO") @OneOf(value = {"DEBUG", "INFO", "WARN", "ERROR"}, ignoreCase = true) String logLevel,
        @Default("localhost,127.0.0.1") String[] allowedHosts
) {}
```

### Example: Config Class

```java
import mxrlin.config.validation.ConfigField;
import mxrlin.config.validation.Default;
import mxrlin.config.validation.FieldScope;
import mxrlin.config.validation.Range;

@FieldScope(onlyTagged = true)
public class DatabaseConfig {

    @ConfigField
    @Default("localhost")
    private String host;

    @ConfigField
    @Default("5432")
    @Range(min = 1, max = 65535)
    private int port;

    // Ignored because @FieldScope(onlyTagged = true) is set and @ConfigField is missing
    private String internalHelper;

    public String getHost() {
        return host;
    }

    public int getPort() {
        return port;
    }
}
```

---

## Controlling Scanned Fields (`@FieldScope` & `@ConfigField`)

By default (`FieldScopeMask.DEFAULT_MASK`), `Extractor` scans `private`, `public`, `protected`, and package-private fields/components without requiring `@ConfigField`.

Use `@FieldScope` on a record or class to customize scanning behavior:

| Attribute | Default | Description |
| :--- | :--- | :--- |
| `onlyTagged()` | `false` | When `true`, only fields or record components annotated with `@ConfigField` are included. |
| `scanPrivate()` | `true` | Includes `private` fields/components when `true`. |
| `scanPublic()` | `true` | Includes `public` fields/components when `true`. |
| `scanProtected()` | `true` | Includes `protected` fields/components when `true`. |
| `scanPackagePrivate()` | `true` | Includes package-private fields/components when `true`. |

Place `@ConfigField` on a field or record component when using `@FieldScope(onlyTagged = true)` to mark it explicitly for configuration loading.

---

## Field Names & Naming Conventions

`FieldProperties` derives the field's name and key tokens using the factory's configured `NameMaps` strategy (defaulting to `NameMaps.CAMELCASE`). Choose field or component names that match your target type's conventions, and configure the naming strategy on `RecordConfigFactory` (see [RecordConfigFactory & NameMaps](RecordConfigFactory-and-NameMaps)).

---

## Built-in Annotations

All built-in validation and default annotations target `RECORD_COMPONENT` and `FIELD` with `RUNTIME` retention:

* **`@Default(value)`:** Provides a fallback value (converted to the target type, including arrays) when a value is missing or null. Runs with `Integer.MAX_VALUE` priority so defaults are applied before other validators check the value.
* **`@Required`:** Fails validation (error code `51`) if the target node or converted value is missing/null.
* **`@NotBlank`:** Fails validation (error code `54`) if a value is blank (or `50` if null/missing).
* **`@Range(min, max)`:** Checks that a numeric value (`long`) lies within `[min, max]` inclusive (error codes `52` for non-numbers, `53` out of range, `56` for non-value nodes).
* **`@OneOf(value, ignoreCase)`:** Checks that a value matches one of the allowed strings in `value` (error code `55` on mismatch, `56` for non-value nodes).

For full validator details and custom validators, see [Validation](Validation).