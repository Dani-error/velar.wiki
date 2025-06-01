# 📦 PlatformPacketAdapter

[Source Code](https://github.com/Dani-error/velar/blob/main/api/src/main/kotlin/dev/dani/velar/api/protocol/PlatformPacketAdapter.kt)

---

## 📘 What is `PlatformPacketAdapter`?

`PlatformPacketAdapter` is a generic, cross-platform interface designed for building **outgoing entity- and player-related packets** on different server implementations like Bukkit, allowing Velar to send protocol-level data in a platform-agnostic way.

---

## 🧩 Core Methods

| Method | Description |
|--------|-------------|
| `createEntitySpawnPacket()` | Create packet to spawn entity. |
| `createEntityRemovePacket()` | Create packet to remove entity. |
| `createPlayerInfoPacket(action)` | Modify tablist visibility or skin info. |
| `createRotationPacket(yaw, pitch)` | Force player/entity rotation. |
| `createAnimationPacket(animation)` | Trigger entity animation. |
| `createEquipmentPacket(slot, item)` | Equip item in a specific slot. |
| `createCustomPayloadPacket(channelId, payload)` | Send plugin message packet. |
| `createEntityMetaPacket(metadata, value)` | Update entity metadata. |
| `createTeamsPacket(mode, teamName, info, players)` | Modify scoreboard teams. |
| `initialize(platform)` | Called to initialize the adapter with a `Platform` context. |

---

## 🎮 Bukkit Support

### 🔁 Dynamic Adapter

[BukkitProtocolAdapter.kt](https://github.com/Dani-error/velar/blob/main/platform/bukkit/src/main/kotlin/dev/dani/velar/bukkit/protocol/impl/BukkitProtocolAdapter.kt)

Use:

```kotlin
val adapter = BukkitProtocolAdapter.packetAdapter()
```
It auto-selects:
   * ✅ [ProtocolLib](https://github.com/Dani-error/velar/blob/main/platform/bukkit/src/main/kotlin/dev/dani/velar/bukkit/protocol/impl/ProtocolLibPacketAdapter.kt) – if installed
   * 🛠️ [PacketEvents](https://github.com/Dani-error/velar/blob/main/platform/bukkit/src/main/kotlin/dev/dani/velar/bukkit/protocol/impl/PacketEventsPacketAdapter.kt) – fallback

You can also select explicitly:
```kotlin
val libAdapter = BukkitProtocolAdapter.protocolLib()
val pktEventsAdapter = BukkitProtocolAdapter.packetEvents()
```
Each implements `PlatformPacketAdapter<World, Player, ItemStack, Plugin>`.

---

## 🛠️ Custom Implementation
You can define your own adapter to support other platforms or protocols:

```kotlin
class CustomPacketAdapter : PlatformPacketAdapter<MyWorld, MyPlayer, MyItem, MyPlugin> {

    override fun createEntitySpawnPacket(): OutboundPacket<...> {
        // your custom logic
    }

    // implement all other methods...

    override fun initialize(platform: Platform<MyWorld, MyPlayer, MyItem, MyPlugin>) {
        // optional init logic
    }

}
```