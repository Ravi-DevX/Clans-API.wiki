# API Reference

Everything you need lives in two classes in `com.shyamstudio.clans.api`.

---

## `ClansAPI`

The main entry point. Obtain it with the static `get()`.

```java
ClansAPI api = ClansAPI.get();
```

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `getClan(UUID clanId)` | `ClanProfile` *(nullable)* | A clan by its unique id (the **owner's UUID**). |
| `getClanByPlayer(UUID playerUuid)` | `ClanProfile` *(nullable)* | The clan a player belongs to, or `null` if none. |
| `getClanByTag(String tag)` | `ClanProfile` *(nullable)* | A clan by tag (case-insensitive). |
| `getClanByName(String name)` | `ClanProfile` *(nullable)* | A clan by display name (case-insensitive). |
| `getUser(UUID playerUuid)` | `UserProfile` *(nullable)* | A player's profile (stats, clan membership). May be `null` if offline / not cached. |
| `getClans()` | `Collection<ClanProfile>` | All loaded clans (unmodifiable). |
| `getOnlineUsers()` | `Map<UUID, UserProfile>` | All currently tracked online users (unmodifiable). |

### Static helper

| Method | Returns | Description |
|--------|---------|-------------|
| `ClansAPI.get()` | `ClansAPI` | The active instance. Throws `IllegalStateException` if not registered yet. |

### Example

```java
ClansAPI api = ClansAPI.get();

// By player
ClanProfile a = api.getClanByPlayer(player.getUniqueId());

// By tag
ClanProfile b = api.getClanByTag("WOLVES");

// All clans, sorted by score
api.getClans().stream()
    .sorted(Comparator.comparingDouble(ClanProfile::getScore).reversed())
    .limit(10)
    .forEach(c -> System.out.println(c.getTag() + " -> " + c.getScore()));
```

---

## `ClansProvider`

Holds the runtime instance. You normally only touch `isAvailable()`; `get()` here is what
`ClansAPI.get()` delegates to.

| Method | Returns | Description |
|--------|---------|-------------|
| `ClansProvider.get()` | `ClansAPI` | The active instance (throws if not ready). Prefer `ClansAPI.get()`. |
| `ClansProvider.isAvailable()` | `boolean` | `true` once Clans has registered the API. Use this with `softdepend`. |

> `register(...)` and `unregister()` also exist but are **internal** — only the Clans
> plugin calls them. Do not call them from your plugin.

### Example

```java
if (ClansProvider.isAvailable()) {
    ClansAPI api = ClansAPI.get();
    // ...
} else {
    getLogger().info("Clans not present - clan features disabled.");
}
```

---

## Nullability

Lookup methods return `null` when nothing matches (no clan for that player, unknown tag,
offline uncached user). **Always null-check** the result of a lookup before using it.
Collection getters never return `null` — they return empty collections.

## Thread safety

The Clans plugin is built for **Folia** and uses concurrent collections internally.
Reading via the API from async contexts is safe, but anything that touches Bukkit
(teleporting, opening inventories, sending messages) must run on the correct
thread/region — follow normal Paper/Folia rules in your own code.

See also: **[Models](Models)** · **[Events](Events)**
