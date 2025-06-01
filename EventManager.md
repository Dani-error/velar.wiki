# 🧠 EventManager

[Source Code](https://github.com/Dani-error/velar/blob/main/api/src/main/kotlin/dev/dani/velar/api/event/NPCEventManager.kt)

---

## 📘 What is `NPCEventManager`?

`NPCEventManager` is the core system for handling all **velar NPC-related events**.  
It allows you to **post**, **register**, and **unsubscribe** event handlers with priority ordering and built-in error handling.

---

## 🔧 Interface Methods

| Method | Description |
|--------|-------------|
| `<E : NPCEvent> post(event: E): E` | Dispatches an event to all registered handlers. |
| `<E : NPCEvent> registerEventHandler(eventType, consumer)` | Registers a handler with default priority. |
| `<E : NPCEvent> registerEventHandler(eventType, consumer, priority)` | Registers with explicit priority. |
| `unregisterEventHandlerIf(predicate)` | Removes handlers that match a condition. |

---

## 🏗️ Default Implementation

The default event manager includes:
- Thread-safe internal subscription map.
- Priority-based sorting.
- Debug logging using `PlatformLogger` when exceptions occur.
- Integrated cancellation support via `CancellableNPCEvent`.

Create a default one like this:

```kotlin
val eventManager = NPCEventManager.createDefault(debug = true, logger = myLogger)
```

> You can create your own custom event manager by implementing the NPCEventManager interface to fit your platform’s specific needs.

---

## 📌 Custom Usage Example
Registering a handler for a custom event:

```kotlin
eventManager.registerEventHandler(MyEvent::class.java) { event ->
    println("NPC interacted with ${event.npc.entityId}")
}
```

Removing handlers conditionally:

```kotlin
eventManager.unregisterEventHandlerIf {
    it.eventType == MyEvent::class.java
}
```

---

## 🧩 How It Works Internally
1. Events are passed through the NPC's internal handler.
2. Subscribed handlers are matched by event type.
3. Sorted by priority and executed unless the event is cancelled.
4. Errors are logged if debug is enabled.

