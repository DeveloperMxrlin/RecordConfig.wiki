# RecordConfig

`RecordConfig` loads configuration data from multiple sources into Java **records** or **classes**, maps field names automatically, validates values with annotations, and provides configurable error handling.

## At a Glance

* **Targets:** Java `record`s and standard classes
* **Built-in formats:** `.properties`, `.json`, `.yml` / `.yaml`
* **Naming conventions (`NameMaps`):** `camelCase`, `PascalCase`, `snake_case`, `SCREAMING_SNAKE_CASE`, `kebab-case`, `Train-Case`, `dot.case`
* **Multiple sources & priorities:** Add sources sequentially and resolve overrides by priority
* **Validation & error control:** Annotation-based checks (such as `@Default` and `@Range`) and customizable `ErrorHandler` behavior

## Quick Start

1. **Define a target config** (as a `record` or class using annotations like `@Default` and `@Range`).
2. **Get or build a factory** (`RecordConfigFactory.getDefaultFactory()` or `RecordConfigFactory.builder()...`).
3. **Configure sources and load** (`factory.newLoader().fromResource(...).fromFile(...).load(...)`).

```java
public record AppConfig(
        @Default("localhost") String host,
        @Default("8080") @Range(min = 1, max = 65535) int port
) {}

RecordConfigFactory factory = RecordConfigFactory.getDefaultFactory();
AppConfig config = factory.newLoader()
        .fromResource("/config.yml")
        .fromFile(new File("config-override.properties"))
        .load(AppConfig.class);