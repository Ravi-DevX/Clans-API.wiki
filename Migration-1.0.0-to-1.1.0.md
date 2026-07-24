# Migration: 1.0.0 to 1.1.0

Version 1.1.0 is **binary compatible** with 1.0.0. Everything that compiled and ran
against 1.0.0 keeps working, so you can bump the version first and adopt the new surface
at your own pace.

## 1. Bump the dependency

```kotlin
// Gradle (Kotlin DSL)
compileOnly("com.github.Ravi-DevX:Clans-API:1.1.0")
```

```groovy
// Gradle (Groovy DSL)
compileOnly 'com.github.Ravi-DevX:Clans-API:1.1.0'
```

```xml
<!-- Maven -->
<dependency>
    <groupId>com.github.Ravi-DevX</groupId>
    <artifactId>Clans-API</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

No `plugin.yml` change is required. Keep `depend: [Clans]` (or `softdepend: [Clans]` with
a `ClansProvider.isAvailable()` guard).

## 2. Correct two facts from the old docs

- **`ClanProfile#getClanId()` is a stable, immutable clan id.** The 1.0.0 README described
  it as the owner's UUID. It is **not** necessarily the owner's UUID and is preserved
  across ownership transfers. If your code assumed `getClanId()` equals the owner UUID,
  fix that assumption; use `getOwner().getUuid()` when you actually want the owner.
- **Not every event is cancellable.** The 1.0.0 README stated every event implements
  `Cancellable`. In 1.1.0, `ClanScoreChangeEvent` and `ClanFeatureStateChangeEvent` are
  notification-only and do not implement `Cancellable`. See [Events](Events.md).

## 3. What is new in 1.1.0

### Services on ClansAPI

`ClanService`, `ChatService`, and `PendingRequestService`, reached from
`api.getClanService()`, `api.getChatService()`, and `api.getPendingRequestService()`.
These getters are `default` methods that throw `UnsupportedOperationException` on
implementations predating them, so gate on `api.getApiVersion()` or catch the exception if
you support older Clans builds. See [Services](Services.md).

### Result model

`OperationResult` and `OperationStatus` are returned by every service mutation. Check
`isSuccess()` and branch on `getStatus()`; read machine-readable context from
`getDetails()`.

### New ClansAPI methods (all default, binary safe)

`getApiVersion()`, `getPluginVersion()`, `isFeatureEnabled(ClanFeature)`,
`getChatChannel(UUID)`, plus the three service getters.

### New events

Chat (`ClanChatMessageEvent`, `AllyChatMessageEvent`, `ClanChatModeChangeEvent`), pending
lifecycle (`ClanInviteEvent`, `ClanJoinRequestEvent`, `ClanAllianceRequestEvent`),
ownership (`ClanOwnershipTransferEvent`), settings (`ClanOpenChangeEvent`,
`ClanFriendlyFireChangeEvent`, `ClanDescriptionChangeEvent`, `ClanFlagChangeEvent`), spawn
(`ClanSpawnUpdateEvent`, `ClanSpawnTeleportEvent`), and statistics
(`PlayerStatisticChangeEvent`), plus the notifications `ClanScoreChangeEvent` and
`ClanFeatureStateChangeEvent`. See [Events](Events.md).

### New option enums

`ChatChannel`, `ChatMessageSource`, `ChatModeChangeCause`, `ClanFeature`, `PendingAction`,
and `StatisticChangeCause`.

### New model records

`ClanInvite`, `ClanJoinRequest`, and `ClanAllianceRequest`.

## 4. Move off the deprecated mutators

The direct model setters still exist for compatibility but are now
`@Deprecated(since = "1.1.0")` because they bypass validation, permission, event, limit,
feature, or persistence rules. Migrate to the services.

| Deprecated model call | Replace with |
|-----------------------|--------------|
| `ClanProfile#setTag` / `setName` | `ClanService#renameClan` |
| `ClanProfile#setOpen` | `ClanService#setOpen` |
| `ClanProfile#setFriendlyFire` | `ClanService#setFriendlyFire` |
| `ClanProfile#setDescription` | `ClanService#setDescription` |
| `ClanProfile#setHome` / `setSpawn` | `ClanService#setHome` / `setSpawn` |
| `ClanProfile#setBannerData` | `ClanService#setBannerData` |
| `ClanProfile#addMember` / `removeMember` | `ClanService` invite / join / kick / leave methods |
| `ClanProfile#addAlly` / `removeAlly` | `ClanService` alliance methods |
| `ClanProfile#setBalance` / `deposit` / `withdraw` | `ClanService#deposit` / `withdraw` |
| `ClanProfile#updateScore` / `updateRank` / `save` / `setClosed` | Managed by the plugin / `ClanService` |
| `UserProfile#setClanUuid` / `setStatistic` / `incrementStatistic` | `ClanService` membership and validated operations |
| `MemberProfile#setUsername` / `setRole` | `ClanService#changeRole` |
| `LeaderProfile#transferOwnership` | `ClanService#transferOwnership` |

```java
// 1.0.0 style (still compiles, now deprecated):
clan.deposit(player, 250.0);

// 1.1.0 style:
OperationResult result = api.getClanService().deposit(player, 250.0);
if (!result.isSuccess()) {
    player.sendMessage("Deposit failed: " + result.getStatus());
}
```

See [Models and Threading](Models-and-Threading.md) for the full mapping and the Folia
threading rules that apply to the services.

## 5. Revisit chat moderation

If you moderate chat, integrate with the Clans chat events or channel state rather than the
raw platform chat event. When a private channel or prompt is active, Clans cancels the
underlying platform chat event, so a raw-event-only integration misses clan and ally
traffic. See the [Chat API](Chat-API.md).

## Checklist

- Bump the version to 1.1.0.
- Stop treating `getClanId()` as the owner UUID.
- Do not call `setCancelled` on `ClanScoreChangeEvent` or `ClanFeatureStateChangeEvent`.
- Adopt the services and `OperationResult`.
- Replace deprecated model setters.
- Move chat moderation onto the Clans events / channel state.
