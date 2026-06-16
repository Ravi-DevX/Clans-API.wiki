# Clans API Wiki

The official developer API for the **Clans** Minecraft plugin (Paper / Folia, 1.21+).

[![JitPack](https://jitpack.io/v/Ravi-DevX/Clans-API.svg)](https://jitpack.io/#Ravi-DevX/Clans-API)

This wiki documents how to integrate your plugin with Clans. The API is a **compile-only
contract** — the implementation ships inside the Clans plugin and is provided at runtime,
so you never bundle these classes into your own jar.

---

## Quick links

| Page | What it covers |
|------|----------------|
| **[Getting Started](Getting-Started)** | Add the JitPack dependency, set up `plugin.yml`, make your first call |
| **[API Reference](API-Reference)** | `ClansAPI` and `ClansProvider` — every accessor method |
| **[Models](Models)** | `ClanProfile`, `UserProfile`, `MemberProfile`, `LeaderProfile`, `RoleProfile` |
| **[Events](Events)** | All 11 cancellable events with listener examples |
| **[Examples](Examples)** | Practical, copy-paste recipes |
| **[FAQ](FAQ)** | Common errors and gotchas |

---

## At a glance

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.model.ClanProfile;

ClansAPI api = ClansAPI.get();

ClanProfile clan = api.getClanByPlayer(player.getUniqueId());
if (clan != null) {
    player.sendMessage("You are in " + clan.getDisplayName()
            + " (rank #" + clan.getRank() + ")");
}
```

## What you can do with the API

- Look up clans by **id, player, tag, or name**
- Read clan data: members, roles, allies, home, **bank balance**, score, rank, settings
- Read per-player **statistics** (kills, deaths, blocks, etc.)
- **Listen and react** to every clan action via Bukkit events (create, disband, join, leave, ally, bank, role change, rename, home, chest)

## Design notes

- **Read-oriented + event-driven.** The API exposes queries and events. Write operations
  go through the plugin's own rules (permissions, perks, economy).
- A clan's unique id is the **owner's UUID** (`ClanProfile#getClanId`).
- **Roles use inverted priority** — a *lower* number is a *higher* rank
  (Leader = -1 … Member = 3). See [Models](Models).

> Looking for the source? The public API repo is
> [github.com/Ravi-DevX/Clans-API](https://github.com/Ravi-DevX/Clans-API).
