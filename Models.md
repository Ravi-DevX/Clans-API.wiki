# Models

The objects returned by the [API](API-Reference), all in `com.shyamstudio.clans.api.model`
and `com.shyamstudio.clans.api.option`.

---

## `ClanProfile`

Represents a clan.

### Identity & display
| Method | Returns | Notes |
|--------|---------|-------|
| `getClanId()` | `UUID` | Unique id = the **owner's UUID**. |
| `getTag()` | `String` | Short unique tag. |
| `getName()` | `String` *(nullable)* | Display name, or `null` if unset. |
| `getDisplayName()` | `String` | Name if set, otherwise the tag (color-formatted). |
| `getDescription()` | `String` *(nullable)* | Clan description. |

### Members & owner
| Method | Returns | Notes |
|--------|---------|-------|
| `getOwner()` | `LeaderProfile` | The clan owner. |
| `getMemberList()` | `List<MemberProfile>` | Members **excluding** the owner. |
| `getAllMembers()` | `List<MemberProfile>` | All members **including** the owner. |
| `getMember(UUID)` | `MemberProfile` *(nullable)* | A specific member. |
| `hasMember(UUID)` | `boolean` | Membership check (includes owner). |
| `isOwner(UUID)` | `boolean` | Is this UUID the owner? |

### Allies
| Method | Returns | Notes |
|--------|---------|-------|
| `getAllyList()` | `List<UUID>` | Allied clan ids. |
| `getAllyClans()` | `List<ClanProfile>` | Resolved ally clans (dead refs pruned). |
| `isAlliedWith(ClanProfile)` | `boolean` | Alliance check. |

### Locations
| Method | Returns | Notes |
|--------|---------|-------|
| `getHome()` / `setHome(Location)` | `Location` *(nullable)* | Clan home. |
| `getSpawn()` / `setSpawn(Location)` | `Location` *(nullable)* | Clan spawn (if enabled server-side). |

### Settings & state
| Method | Returns | Notes |
|--------|---------|-------|
| `isOpen()` / `setOpen(boolean)` | `boolean` | Open (anyone can join) vs invite-only. |
| `isFriendlyFire()` / `setFriendlyFire(boolean)` | `boolean` | Whether members can damage each other. |
| `getScore()` | `double` | Calculated clan score. |
| `getRank()` | `int` | Leaderboard rank (1-based; `-1`/`0` if unranked). |
| `getBannerData()` | `String` *(nullable)* | Serialized banner/flag. |
| `isClosed()` | `boolean` | `true` if the clan has been disbanded/soft-deleted. |

### Bank
| Method | Returns | Notes |
|--------|---------|-------|
| `getBalance()` | `double` | Current bank balance. |
| `deposit(Player, double)` | `boolean` | Deposit from the player's Vault economy. Respects rules. |
| `withdraw(Player, double)` | `boolean` | Withdraw to the player. Requires the `BANK_WITHDRAW` privilege. |

> Setters such as `setHome`, `setOpen`, `setFriendlyFire`, `setName`, `setDescription`
> persist automatically. Mutating helpers (`deposit`/`withdraw`) enforce permissions,
> economy availability, and fire events — they may return `false`.

---

## `UserProfile`

Represents a player within the clan system.

| Method | Returns | Notes |
|--------|---------|-------|
| `getUuid()` | `UUID` | Player UUID. |
| `getName()` | `String` | Player name. |
| `getClanUuid()` | `UUID` *(nullable)* | Id of the clan they belong to. |
| `hasClan()` | `boolean` | Convenience for `getClanUuid() != null`. |
| `getStatistic(ProfileMetric)` | `int` | A single stat value. |
| `getMaxMembers()` | `int` | Perk-based member limit (`-1` = unlimited). |
| `getMaxAllies()` | `int` | Perk-based ally limit (`-1` = unlimited). |

---

## `MemberProfile`

A member of a clan.

| Method | Returns | Notes |
|--------|---------|-------|
| `getUuid()` | `UUID` | Member UUID. |
| `getUsername()` | `String` | Cached username. |
| `getRole()` | `RoleProfile` | Their role. |
| `hasPermission(ClanPrivilege)` | `boolean` | Permission check via their role. |
| `isOwner()` | `boolean` | `true` only for the owner. |

## `LeaderProfile`

Extends `MemberProfile`. Returned by `ClanProfile#getOwner()`. `isOwner()` is always
`true` and the owner implicitly holds every privilege.

---

## `RoleProfile`

A role in the clan hierarchy.

| Method | Returns | Notes |
|--------|---------|-------|
| `getName()` | `String` | Role name (e.g. "Officer"). |
| `getPriority()` | `int` | **Lower = higher rank.** |
| `getPermissions()` | `Set<ClanPrivilege>` | Granted privileges. |
| `hasPermission(ClanPrivilege)` | `boolean` | Permission check. |
| `isHigherThan(RoleProfile)` | `boolean` | Rank comparison (prefer this over raw numbers). |
| `isHigherOrEqual(RoleProfile)` | `boolean` | Rank comparison. |
| `getSymbol()` / `getColor()` / `getDisplayName()` | `String` | Display helpers. |

### ⚠️ Inverted priority

Roles rank by **ascending priority where lower means higher**:

| Role | Priority |
|------|----------|
| Leader | `-1` |
| Co-Leader | `0` |
| Officer | `1` |
| Trusted | `2` |
| Member | `3` |

Always use `isHigherThan` / `isHigherOrEqual` instead of comparing `getPriority()`
yourself, so your code keeps working if roles are reconfigured.

---

## `ClanPrivilege` (enum)

`com.shyamstudio.clans.api.option.ClanPrivilege` — per-role permissions:

`INVITE_MEMBERS` · `KICK_MEMBERS` · `PROMOTE_MEMBERS` · `DEMOTE_MEMBERS` ·
`RENAME_CLAN` · `SET_TAG` · `DEFINE_HOME` · `DELETE_HOME` · `TELEPORT_HOME` ·
`OPEN_VAULT` · `ALLIANCE_CONTROL` · `MODIFY_FRIENDLY_FIRE` · `TOGGLE_OPEN_CLOSED` ·
`EDIT_FLAG` · `ACCEPT_REQUESTS` · `USE_CLAN_CHAT` · `USE_ALLY_CHAT` · `SET_SPAWN` ·
`USE_SPAWN` · `SET_DESCRIPTION` · `BANK_DEPOSIT` · `BANK_WITHDRAW` · `VIEW_STATS`

```java
MemberProfile member = clan.getMember(player.getUniqueId());
if (member != null && member.hasPermission(ClanPrivilege.OPEN_VAULT)) {
    // allowed to open the clan chest
}
```

## `ProfileMetric` (enum)

`com.shyamstudio.clans.api.option.ProfileMetric` — tracked statistics:

`KILLS` · `DEATHS` · `DIAMONDS_MINED` · `SCRAP_SMELTED` · `BLOCKS_PLACED` ·
`BLOCKS_BROKEN` · `MOBS_KILLED`

```java
UserProfile user = api.getUser(player.getUniqueId());
int kills = user != null ? user.getStatistic(ProfileMetric.KILLS) : 0;
```

See also: **[API Reference](API-Reference)** · **[Events](Events)** · **[Examples](Examples)**
