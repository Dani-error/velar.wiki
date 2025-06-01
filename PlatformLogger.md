# 📘 PlatformLogger

[Source Code](https://github.com/Dani-error/velar/blob/main/api/src/main/kotlin/dev/dani/velar/api/platform/log/PlatformLogger.kt)

---

## 🔧 What is `PlatformLogger`?

`PlatformLogger` is an abstraction layer for platform-specific logging used internally in **velar**. It provides consistent log formatting across different server implementations while allowing you to integrate with your own logging system if needed.

---

## 🧱 Interface Methods

| Method | Description |
|--------|-------------|
| `info(message: String)` | Logs an informational message. |
| `warning(message: String)` | Logs a warning. |
| `error(message: String)` | Logs an error message. |
| `error(message: String, exception: Throwable?)` | Logs an error with an optional stack trace. |

---

## 🚀 Built-in Implementations

- **`PlatformLogger.nop()`**  
  Returns a no-op logger that ignores all log calls. Useful for silent mode/testing.

- **`PlatformLogger.fromJul(logger: java.util.logging.Logger)`**  
  Wraps an existing `java.util.logging.Logger` into a `PlatformLogger`.

---

## 🧩 Custom Implementation Example

You can create your own logger to integrate with another system:

```kotlin
class PlatformLoggerCustom : PlatformLogger {
    override fun info(message: String) = println("[INFO] $message")
    override fun warning(message: String) = println("[WARN] $message")
    override fun error(message: String) = println("[ERROR] $message")
    override fun error(message: String, exception: Throwable?) {
        println("[ERROR] $message")
        exception?.printStackTrace()
    }
}
```

Just pass it to the platform builder:
```kotlin
    .logger(PlatformLoggerCustom())
    .build()
```