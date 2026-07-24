# Events

All events live in `com.shyamstudio.clans.api.event` and extend Bukkit's `Event`. Register
listeners the usual way with `@EventHandler`.

Two things to keep in mind across every event:

- **Not every event is cancellable.** `ClanScoreChangeEvent` and
  `ClanFeatureStateChangeEvent` are notification-only and do not implement `Cancellable`.
  Check the tables below before calling `setCancelled`.
- **Events may be asynchronous.** On Folia and Paper many events are constructed with
  `!Bukkit.isPrimaryThread()`. Call `isAsynchronous()` before touching thread-confined
  Bukkit state, and call services from the main / owning thread. See
  [Models and Threading](Models-and-Threading.md).

"Mutable fields" below lists the setters an event exposes beyond `setCancelled`.

## Chat

| Event | Cancellable | Mutable fields |
|-------|-------------|----------------|
| `ClanChatMessageEvent` | Yes | `setMessage(String)` (blank rejected), `getRecipients()` set, `setRecipients(Set)` |
| `AllyChatMessageEvent` | Yes | `setMessage(String)` (blank rejected), `getRecipients()` set, `setRecipients(Set)` |
| `ClanChatModeChangeEvent` | Yes | `setNewChannel(ChatChannel)` |

The message events also expose `getSource()` (`ChatMessageSource`) and a fixed
`getChannel()` (`CLAN` or `ALLY`). `ClanChatModeChangeEvent` exposes `getOldChannel()`,
`getNewChannel()`, and `getCause()` (`ChatModeChangeCause`). Full detail on the
[Chat API](Chat-API.md) page.

## Pending lifecycle (invites, join requests, alliance requests)

These fire before a lifecycle action is applied to a pending invitation or request. Each
carries a `PendingAction` (`SEND`, `CANCEL`, `ACCEPT`, `DENY`, `EXPIRE`) via `getAction()`.
The actor may be `null` when the action is an automatic `EXPIRE`.

| Event | Cancellable | Key accessors |
|-------|-------------|---------------|
| `ClanInviteEvent` | Yes | `getActor()` (nullable), `getClan()`, `getInvite()` (`ClanInvite`), `getTargetPlayerUuid()`, `getAction()` |
| `ClanJoinRequestEvent` | Yes | `getActor()` (nullable), `getClan()`, `getRequest()` (`ClanJoinRequest`), `getRequesterUuid()`, `getAction()` |
| `ClanAllianceRequestEvent` | Yes | `getActor()` (nullable), `getSourceClan()`, `getTargetClan()`, `getRequest()` (`ClanAllianceRequest`), `getAction()` |

None of these expose value setters beyond `setCancelled`; the request payloads
(`ClanInvite`, `ClanJoinRequest`, `ClanAllianceRequest`) are immutable records. See
[Models and Threading](Models-and-Threading.md#pending-request-records).

## Membership lifecycle

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanCreateEvent` | Yes | `setTag(String)` (blank rejected) | `getPlayer()`, `getTag()` |
| `PlayerJoinClanEvent` | Yes | none | `getUser()`, `getClan()`, `getActor()` (nullable), `getReason()` (`OPEN_CLAN`, `INVITE_ACCEPTED`, `JOIN_REQUEST_ACCEPTED`, `ADMIN`, `API`, `UNKNOWN`) |
| `PlayerLeaveClanEvent` | Yes | none | `getPlayerUuid()`, `getPlayerName()`, `getClan()`, `getReason()` (`LEAVE`, `KICKED`, `CLAN_DISBANDED`), `getActor()` (nullable) |
| `ClanRoleChangeEvent` | Yes | `setNewRole(RoleProfile)` | `getClan()`, `getMember()`, `getOldRole()`, `getSender()` |
| `ClanDisbandEvent` | Yes | none | `getPlayer()`, `getClan()`, `getReason()` (`LEADER_DISBAND`, `ADMIN_FORCE_DISBAND`) |

## Ownership

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanOwnershipTransferEvent` | Yes | `setNewOwner(MemberProfile)` | `getActor()`, `getClan()`, `getOldOwner()` (`LeaderProfile`) |

## Rename

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanRenameEvent` | Yes | `setNewTag(String)`, `setNewName(String)` | `getOldTag()`, `getOldName()`, `isTagChange()` / `isNameChange()`, `getSender()` (nullable) |

## Settings

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanOpenChangeEvent` | Yes | `setNewOpen(boolean)` | `getActor()`, `getClan()`, `isOldOpen()`, `isNewOpen()` |
| `ClanFriendlyFireChangeEvent` | Yes | `setNewEnabled(boolean)` (alias `setEnabled`) | `getActor()`, `isOldEnabled()` / `wasEnabled()`, `isNewEnabled()` / `isEnabled()` |
| `ClanDescriptionChangeEvent` | Yes | `setNewDescription(String)` (nullable) | `getActor()`, `getOldDescription()`, `getNewDescription()` |
| `ClanFlagChangeEvent` | Yes | `setNewFlagData(String)` (nullable) | `getActor()`, `getOldFlagData()`, `getNewFlagData()` (serialized banner/flag data) |

## Spawn and home

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanHomeUpdateEvent` | Yes | `setNewLocation(Location)` (null deletes) | `getAction()` (`SET`, `DELETE`), `getOldLocation()`, `getSender()` |
| `ClanHomeTeleportEvent` | Yes | `setHomeLocation(Location)` | `getPlayer()`, `getClan()`, `getHomeLocation()` |
| `ClanSpawnUpdateEvent` | Yes | `setNewLocation(Location)` (null deletes), `setAction(Action)` | `getAction()` (`SET`, `DELETE`), `getOldLocation()`, `getActor()` |
| `ClanSpawnTeleportEvent` | Yes | `setDestination(Location)` | `getPlayer()`, `getClan()`, `getDestination()` |

## Alliances (formed / broken)

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanAllyChangeEvent` | Yes | none | `getClanA()`, `getClanB()`, `getAction()` (`ALLY`, `UNALLY`), `getActor()` (nullable) |

This is the applied alliance change. The request lifecycle before it is
`ClanAllianceRequestEvent` (see Pending lifecycle above).

## Bank

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanBankTransactionEvent` | Yes | `setAmount(double)` (finite, > 0) | `getPlayer()`, `getClan()`, `getAmount()`, `getTransactionType()` (`DEPOSIT`, `WITHDRAW`) |

## Chest

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `ClanChestOpenEvent` | Yes | none | `getPlayer()`, `getClan()` |

## Statistics

| Event | Cancellable | Mutable fields | Notes |
|-------|-------------|----------------|-------|
| `PlayerStatisticChangeEvent` | Yes | `setNewValue(int)` | `getUser()`, `getPlayerUuid()`, `getStatistic()` (`ProfileMetric`), `getOldValue()`, `getNewValue()`, `getCause()` (`StatisticChangeCause`), `getActor()` (nullable) |

`PlayerStatisticChangeEvent` fires **before** a tracked statistic changes and can be
cancelled or have its target value rewritten. This is distinct from the score and feature
notifications below.

## Notifications (not cancellable)

These fire **after** a change and do not implement `Cancellable`. They exist to inform
listeners, not to veto anything.

| Event | Cancellable | Accessors |
|-------|-------------|-----------|
| `ClanScoreChangeEvent` | No | `getClan()`, `getOldScore()`, `getNewScore()` |
| `ClanFeatureStateChangeEvent` | No | `getFeature()` (`ClanFeature`), `wasEnabled()` / `isOldEnabled()`, `isEnabled()` / `isNewEnabled()` |

Calling `setCancelled` on these is a compile error because they do not implement
`Cancellable`. React to them instead of trying to block them.

## Example listener

```java
import com.shyamstudio.clans.api.event.ClanScoreChangeEvent;
import com.shyamstudio.clans.api.event.PlayerStatisticChangeEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class ClanEventListener implements Listener {

    // Cancellable: veto or rewrite before it applies.
    @EventHandler
    public void onStatChange(PlayerStatisticChangeEvent event) {
        if (event.getNewValue() < 0) {
            event.setCancelled(true);
        }
    }

    // Notification-only: observe, do not cancel.
    @EventHandler
    public void onScoreChange(ClanScoreChangeEvent event) {
        getLogger().info(event.getClan().getTag()
                + " score " + event.getOldScore() + " -> " + event.getNewScore());
    }
}
```

See [Services](Services.md) to trigger these changes through validated calls, and the
[Chat API](Chat-API.md) for the chat events in depth.
