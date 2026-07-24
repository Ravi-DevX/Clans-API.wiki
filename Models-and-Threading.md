# Models and Threading

This page covers the read model interfaces, the immutable request records, the deprecated
mutators you should stop calling, and the threading rules for Folia and Paper.

## The read model

The model types in `com.shyamstudio.clans.api.model` are primarily a **read model**. Read
freely; mutate through the [services](Services.md).

### ClanProfile

A clan's read surface: `getClanId()`, `getOwner()` (`LeaderProfile`), `getTag()` /
`getName()` / `getDisplayName()`, `getMemberList()` (excludes owner), `getAllMembers()`
(includes owner), `getAllyList()` (UUIDs), `getAllyClans()` (resolved profiles),
`getHome()`, `getSpawn()`, `getDescription()`, `getInventory()`, `getInventoryAsMap()`,
`isFriendlyFire()`, `isOpen()`, `getScore()`, `getRank()`, `isTagChanged()`,
`getBannerData()`, `getBalance()`, plus membership and alliance queries such as
`getMember(UUID)`, `hasMember(UUID)`, `isOwner(UUID)`, and `isAlliedWith(ClanProfile)`.

`getClanId()` returns a **stable, immutable clan identifier**. It does **not** necessarily
equal the owner's UUID, and it is preserved across ownership transfers. Do not assume the
clan id is the owner's UUID.

### UserProfile

A player's read surface: `getUuid()`, `getName()`, `getClanUuid()`, `hasClan()`,
`getStatistic(ProfileMetric)`, `getMaxMembers()`, and `getMaxAllies()`.

### MemberProfile and LeaderProfile

`MemberProfile` exposes `getUuid()`, `getUsername()`, `getRole()` (`RoleProfile`),
`hasPermission(ClanPrivilege)`, and `isOwner()`. `LeaderProfile extends MemberProfile`,
overrides `isOwner()` to `true`, and represents the clan owner.

### RoleProfile

`getName()`, `getPriority()`, `getPermissions()` (`Set<ClanPrivilege>`),
`hasPermission(ClanPrivilege)`, `getSymbol()`, `getColor()`, and `getDisplayName()`.

Roles use **inverted priority**: a lower priority number is a higher rank (Leader = -1,
then 0, 1, 2, ...). Compare with `isHigherThan(RoleProfile)` or
`isHigherOrEqual(RoleProfile)` rather than comparing numbers by hand.

### Read-only collections

Collections and profiles returned by the read model, and the `ClansAPI` accessors
`getClans()` and `getOnlineUsers()`, should be treated as read-only. An implementation may
return a **live view** that changes as clans and users load or unload. Copy the collection
when you need a stable snapshot:

```java
List<MemberProfile> snapshot = new ArrayList<>(clan.getAllMembers());
```

The Bukkit `Inventory` from `ClanProfile#getInventory()` is live and mutable; mutating it
directly bypasses feature, permission, event, and persistence rules.

## Pending request records

The pending payloads are immutable Java records:

| Record | Components |
|--------|-----------|
| `ClanInvite` | `clanId`, `targetPlayerUuid`, `createdAt`, `expiresAt` |
| `ClanJoinRequest` | `clanId`, `playerUuid`, `createdAt`, `expiresAt` |
| `ClanAllianceRequest` | `sourceClanId`, `targetClanId`, `createdAt`, `expiresAt` |

Access components with the record accessors, for example `invite.targetPlayerUuid()` or
`request.expiresAt()`. Retrieve them from the
[PendingRequestService](Services.md#pendingrequestservice).

## Deprecated mutators: use the services instead

For 1.0.0 binary compatibility the model interfaces still expose direct setters, but they
are all `@Deprecated(since = "1.1.0")` because they bypass one or more validation,
permission, event, limit, feature, or persistence rules. Replace each with the
corresponding [ClanService](Services.md#clanservice) call.

| Deprecated model call | Replace with |
|-----------------------|--------------|
| `ClanProfile#setTag` / `setName` | `ClanService#renameClan` |
| `ClanProfile#setOpen` | `ClanService#setOpen` |
| `ClanProfile#setFriendlyFire` | `ClanService#setFriendlyFire` |
| `ClanProfile#setDescription` | `ClanService#setDescription` |
| `ClanProfile#setHome` | `ClanService#setHome` |
| `ClanProfile#setSpawn` | `ClanService#setSpawn` |
| `ClanProfile#setBannerData` | `ClanService#setBannerData` |
| `ClanProfile#addMember` / `removeMember` | `ClanService` invite / join / kick / leave methods |
| `ClanProfile#addAlly` / `removeAlly` | `ClanService` alliance methods |
| `ClanProfile#setBalance` / `deposit` / `withdraw` | `ClanService#deposit` / `withdraw` |
| `ClanProfile#updateScore` / `updateRank` | Managed by the plugin; do not set directly |
| `ClanProfile#save` / `setClosed` | Managed by `ClanService` (for example `disband`) |
| `UserProfile#setClanUuid` | `ClanService` membership methods |
| `UserProfile#setStatistic` / `incrementStatistic` | Validated plugin operations |
| `MemberProfile#setUsername` / `setRole` | `ClanService#changeRole` (usernames are plugin-maintained) |
| `LeaderProfile#transferOwnership` | `ClanService#transferOwnership` |

```java
// Deprecated - bypasses validation, events, and persistence:
clan.setOpen(true);

// Preferred - validated, fires events, persists, returns a result:
OperationResult result = api.getClanService().setOpen(actor, true);
```

## Threading (Folia and Paper)

Clans targets Paper and Folia. Two rules keep integrations safe:

1. **Events may be asynchronous.** Most events are constructed with
   `!Bukkit.isPrimaryThread()`, so they can fire off the main thread. Call
   `event.isAsynchronous()` before touching thread-confined Bukkit state (teleporting,
   modifying inventories, sending some API calls). Do not assume you are on the main
   thread inside a listener.

2. **Call services from the main / owning thread.** The services apply the same rules as
   the built-in commands and expect to run on the thread that owns the affected region or
   entity. On Folia, schedule onto the owning region's scheduler; on Paper, run on the
   main thread.

```java
@EventHandler
public void onClanChat(ClanChatMessageEvent event) {
    if (event.isAsynchronous()) {
        // Defer main-thread-only work; the message set/cancel below is safe here.
    }
    event.setMessage(sanitize(event.getMessage()));
}
```

Reading immutable snapshots (records, copied collections, primitive getters) is safe from
any thread. Live views may change concurrently, so copy them before iterating on another
thread.

See [Services](Services.md) for the service methods and [Events](Events.md) for which
events are cancellable.
