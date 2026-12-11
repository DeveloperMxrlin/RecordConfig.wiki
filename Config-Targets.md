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