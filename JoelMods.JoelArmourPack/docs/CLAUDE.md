# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Community-driven Hytale developer documentation compiled from ~80,000 lines of Discord conversations. The source MDX files live in `hytale-dev-doc-main/hytale-docs/src/content/`. This is reference material for building Hytale plugins — not a runnable project in this context.

## Hytale Plugin Development — Key Reference

### Plugin Structure

Plugins are Java JARs placed in the server's `mods/` folder (or per-save `mods/` folder). The main class extends `JavaPlugin` with three lifecycle methods:

- `setup()` — Register events, commands, systems (called first)
- `start()` — Initialize resources, load configs
- `shutdown()` — Save data, cleanup

**manifest.json** (must be at JAR root in `src/main/resources/`):
```json
{
  "Group": "com.example",
  "Name": "MyPlugin",
  "Version": "1.0.0",
  "Main": "com.example.myplugin.MyPlugin",
  "ServerVersion": "*",
  "Dependencies": {},
  "IncludesAssetPack": false
}
```

Field names are **case-sensitive**. `Group` + `Name` form the mod identifier (e.g., `JoelMods:JoelArmourPack`).

### Java Version

**Java 25 required** (not 21). Use Eclipse Temurin 25. The server JAR won't work on older versions.

### ECS Architecture

Hytale uses a custom Entity Component System. Components are pure data; systems contain logic.

**Accessing player data:**
```java
Ref<EntityStore> ref = event.getPlayerRef();
Store<EntityStore> store = ref.getStore();
Player player = store.getComponent(ref, Player.getComponentType());
```

**ComponentUpdateType** has 25 types: Nameplate, Model, Equipment, Transform, etc.

### Event System

- `register()` — Synchronous, runs on world thread
- `registerAsync()` / `registerAsyncGlobal()` — Async events
- `registerGlobal()` — Global synchronous

**Key events:** `PlayerReadyEvent`, `PlayerConnectEvent`, `PlayerDisconnectEvent`, `PlayerChatEvent` (async only!), `BreakBlockEvent`, `PlaceBlockEvent`, `DamageEvent`, `DeathEvent`, `StartWorldEvent`, `LivingEntityInventoryChangeEvent`, `CraftRecipeEvent`

ECS events (`BreakBlockEvent`, `DamageEvent`, etc.) require `EntityEventSystem` registration.

### Thread Safety — Critical

Each world runs on its own thread. Accessing components from the wrong thread causes `"Assert not in thread!"`.

**Solutions:**
1. Use `AbstractPlayerCommand` for commands that access components
2. Use `world.execute()` to schedule work on the world thread
3. Use `EntityEventSystem` for event-based component access

### Commands

- `CommandBase` — Simple commands (scheduler thread)
- `AbstractPlayerCommand` — Commands needing component access (auto-handles thread context)
- `AbstractAsyncCommand` — Long-running/blocking work
- `AbstractCommandCollection` — Subcommands

Arguments: `withRequiredArg`, `withOptionalArg`, `withDefaultArg`, `withFlagArg` using `ArgTypes`.

### Teleportation

**Correct:** Add a `Teleport` component:
```java
Teleport teleport = new Teleport(position, rotation);
store.addComponent(ref, Teleport.getComponentType(), teleport);
```
**Wrong:** Direct `TransformComponent.setPosition()` causes desync.

### Custom UI

Uses NoesisGUI (C++ framework with XAML-based `.ui` files in BSON format):
- `BasicCustomUIPage` / `InteractiveCustomUIPage` — Full-screen UI
- Inventory-style windows
- `CustomUIHud` — Persistent HUD (one per player per plugin)
- `UICommandBuilder` for loading layouts and setting values
- `UIEventBuilder` for binding events

### Configuration & Codecs

- BSON (Binary JSON) format for configs
- `BuilderCodec` for complex objects
- Network uses Zstd compression
- Load configs via `withConfig("config", codec)` returning `Config<T>`

### Permissions

Built-in system (no LuckPerms needed). File: `permissions.json` with users and groups.
- API: `player.hasPermission("node.name")`
- Convention: `plugin.category.action` (e.g., `myplugin.teleport.spawn`)

### Logging

`getLogger().atInfo().log()`, `atSevere()`, `atWarning()`, `atFine()`
Static: `HytaleLogger.getLogger(Class)`

## Server Reference

- **Protocol:** QUIC over UDP, port **5520** (not TCP)
- **Tick rate:** 30 TPS
- **No SRV records** initially
- **Transfer packets** move players between servers (4KB payload max, no proxy needed, always verify signatures)
- **70+ built-in modules** that can be disabled
- **Memory:** ~1.8GB idle, ~12GB for 70 players. Exploration is the biggest RAM consumer — pre-generate worlds.
- **View distance:** Default 32 (very high), recommend 10-12

## Common Pitfalls

- **Hot-reload is broken** — always stop server, replace JAR, restart (ZipException otherwise)
- **PlayerChatEvent is async** — must use `registerAsyncGlobal()`, not `register()`
- **CGNAT blocks port forwarding** — need a VPS or tunneling service
- **manifest.json field names are case-sensitive** — `Main` not `main`
- **No public OAuth** — usernames can change, always store UUID
- **Kotlin works** but you must shade the Kotlin stdlib into your JAR
- **C# is client-only** — no server plugin support

## Documentation File Map

All content in `hytale-dev-doc-main/hytale-docs/src/content/`:

| Path | Topic |
|------|-------|
| `plugin-development/getting-started.mdx` | Plugin setup, manifest, main class |
| `plugin-development/lifecycle.mdx` | setup/start/shutdown lifecycle |
| `plugin-development/event-system.mdx` | Events, sync/async registration |
| `plugin-development/ecs-architecture.mdx` | ECS, components, systems, stores |
| `plugin-development/commands.mdx` | Command types, arguments, permissions |
| `plugin-development/player-data.mdx` | Player access patterns, persistence |
| `plugin-development/permissions.mdx` | Permission system, groups |
| `plugin-development/permissions-advanced.mdx` | Custom permission providers |
| `plugin-development/configuration.mdx` | Config loading, codecs |
| `plugin-development/codecs.mdx` | BSON codecs, serialization |
| `plugin-development/custom-ui.mdx` | NoesisGUI, pages, windows, HUD |
| `plugin-development/teleportation.mdx` | Correct teleport via component |
| `plugin-development/thread-safety.mdx` | World threads, execute() pattern |
| `plugin-development/logging.mdx` | Logger API, Sentry integration |
| `plugin-development/examples.mdx` | Economy, warp, PvP arena, anti-cheat |
| `server-setup/folder-structure.mdx` | Server directory layout |
| `server-setup/networking.mdx` | QUIC/UDP, transfer packets |
| `server-setup/port-forwarding.mdx` | Port 5520 UDP, firewall, CGNAT |
| `server-setup/hosting-providers.mdx` | Hetzner, OVH, Nitrado comparisons |
| `server-setup/performance-optimization.mdx` | JVM flags, GC tuning, view distance |
| `server-setup/multi-server.mdx` | Transfer packets, Redis, shared DB |
| `getting-started/java-setup.mdx` | Java 25 install (Temurin) |
| `getting-started/java-version.mdx` | Why Java 25, not 21 |
| `programming-languages.mdx` | Java, Kotlin, C#, JS comparison |
| `common-issues.mdx` | Troubleshooting, known bugs |
| `community-resources.mdx` | Tools, repos, hosting, DDoS protection |
