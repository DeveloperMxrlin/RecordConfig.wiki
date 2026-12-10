# Error Codes

Error codes communicate what went wrong during setup, parsing, validation, and instantiation.

## Numbering Rules

* **Exceptions (`< 100` vs. `>= 100`):**
  * Codes **below `100`** typically do **not** have an attached exception.
  * Codes **at or above `100`** typically have an attached exception accessible via `#getException()`.
* **Multiplier rule (`* 10`):** A base error code multiplied by `10` generally represents the exception-backed variant of that error category/case (e.g., `10` -> `100`, `30` -> `300`, `70` -> `700`). Specific sub-cases may increment the last digit (such as `101`, `301`, `701`).

### Error Ranges

| Range | Area |
| :--- | :--- |
| `0–9` | General errors |
| `10–29` | `ConfigLoader` setup errors |
| `30–49` | Source parsing errors |
| `50–69` | Validation errors |
| `70–89` *(and `700+` variants)* | Instantiation errors |

---

## Reference Table

### General (`0–9` / `100+`)

| Code | Description |
| :--- | :--- |
| `1` | A provided argument or value is `null` (for example, a `Source` or `Path`). |
| `2` | No parser for the source file extension is registered in the parser registry. |
| `100` | An error occurred while reading from an `InputStream`. |
| `101` | The stream for a `Source` could not be opened. |

### Setup (`10–29` / `110+`)

| Code | Description |
| :--- | :--- |
| `10` | `Source` is `null` during `ConfigLoader` setup. |
| `11` | `URL` is `null` during `ConfigLoader` setup. |
| `12` | `File` is `null` during `ConfigLoader` setup. |
| `13` | Resource path is `null` or blank during `ConfigLoader` setup. |
| `14` | The requested resource could not be found. |
| `15` | Classpath resource path is `null` or blank during `ConfigLoader` setup. |
| `16` | The requested classpath resource could not be found. |
| `17` | Path string is `null`. |
| `110` | A `URL` could not be converted into a `Path`. |

### Parsing (`30–49` / `300+`)

| Code | Description |
| :--- | :--- |
| `38` | The parse result is `null` or empty (usually accompanied by earlier errors explaining the root cause). |
| `39` | The parsed root node is not an `ObjectNode`. |
| `300` | An unexpected error occurred while reading or parsing an `InputStream`. |
| `301` | An error occurred while reading the next line from a reader. |
| `303` | A parsed value could not be converted to the target field's type. |
| `304` | A source contains invalid syntax. |

### Validation (`50–69`)

| Code | Description |
| :--- | :--- |
| `50` | A validator expecting a non-null config value encountered `null`. |
| `51` | The `Required` validator encountered a `null` value. |
| `52` | The `Range` validator received a non-numeric value. |
| `53` | The `Range` validator received a number outside the allowed range. |
| `54` | The `Blank` validator received a blank value. |
| `55` | The `OneOf` validator received a value that is not present in the allowed array. |
| `56` | Unsupported operation: a validator (such as `Range` or `OneOf`) was run on an array value. |

### Instantiation (`70–89` / `700+`)

| Code | Description |
| :--- | :--- |
| `700` | An exception was thrown while instantiating a class. |
| `701` | An instance of the target class could not be created. |
| `702` | An exception was thrown while instantiating a record. |
| `703` | The target record could not be instantiated. |
