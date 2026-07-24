# Services

Version 1.1.0 adds three services, all reached from `ClansAPI`:

```java
ClanService clans = api.getClanService();
ChatService chat = api.getChatService();
PendingRequestService pending = api.getPendingRequestService();
```

Each getter is a `default` method that throws `UnsupportedOperationException` on an
implementation that predates the service. A real 1.1.0+ Clans build returns the live
service. If you support older Clans versions, catch that exception or gate on
`api.getApiVersion()`.

Every mutation returns an [OperationResult](#operationresult-and-operationstatus). Prefer
these services over the deprecated model setters (see
[Models and Threading](Models-and-Threading.md)); the services apply the same feature,
permission, limit, persistence, and event rules as the built-in commands. Call them from
the main / owning thread.

## ClanService

Validated clan mutations. All methods return `OperationResult`.

### Membership

| Method | Purpose |
|--------|---------|
| `inviteMember(Player actor, UUID targetPlayerUuid)` | Invite a player to the actor's clan |
| `respondToInvite(Player player, UUID clanId, boolean accept)` | Accept or deny an invite the player received |
| `requestToJoin(Player player, UUID clanId)` | Request to join a clan |
| `respondToJoinRequest(Player actor, UUID requesterUuid, boolean accept)` | Accept or deny a join request |
| `leaveClan(Player player)` | Leave the player's current clan |
| `kickMember(Player actor, UUID targetPlayerUuid)` | Kick a member |
| `changeRole(Player actor, UUID targetPlayerUuid, String roleName)` | Change a member's role |
| `transferOwnership(Player actor, UUID targetPlayerUuid)` | Transfer ownership to a member |

### Alliances

| Method | Purpose |
|--------|---------|
| `requestAlliance(Player actor, UUID targetClanId)` | Send an alliance request |
| `respondToAllianceRequest(Player actor, UUID sourceClanId, boolean accept)` | Accept or deny an incoming request |
| `cancelAllianceRequest(Player actor, UUID targetClanId)` | Cancel a request the clan sent |
| `removeAlliance(Player actor, UUID targetClanId)` | Break an existing alliance |

### Settings

| Method | Purpose |
|--------|---------|
| `renameClan(CommandSender actor, UUID clanId, String newName)` | Rename a clan (accepts a `CommandSender`, so console works) |
| `setOpen(Player actor, boolean open)` | Toggle open / closed membership |
| `setFriendlyFire(Player actor, boolean enabled)` | Toggle friendly fire |
| `setDescription(Player actor, String description)` | Set or clear (`null`) the description |
| `setHome(Player actor, Location location)` | Set or clear (`null`) the clan home |
| `setSpawn(Player actor, Location location)` | Set or clear (`null`) the clan spawn |
| `setBannerData(Player actor, String bannerData)` | Set or clear (`null`) serialized banner data |

### Lifecycle and bank

| Method | Purpose |
|--------|---------|
| `disband(Player actor)` | Disband the actor's clan |
| `deposit(Player actor, double amount)` | Deposit into the clan bank |
| `withdraw(Player actor, double amount)` | Withdraw from the clan bank |

```java
OperationResult result = clans.kickMember(actor, targetUuid);
if (!result.isSuccess()) {
    switch (result.getStatus()) {
        case NOT_ALLOWED -> actor.sendMessage("You cannot kick that member.");
        case NOT_MEMBER  -> actor.sendMessage("That player is not in your clan.");
        default          -> actor.sendMessage("Failed: " + result.getStatus());
    }
}
```

## ChatService

Controlled access to clan and ally chat state and delivery.

| Method | Purpose |
|--------|---------|
| `getChannel(UUID playerUuid)` | Effective channel; disabled channels report `PUBLIC` |
| `setChannel(Player player, ChatChannel channel)` | Switch channel (cause defaults to `ChatModeChangeCause.API`) |
| `setChannel(Player player, ChatChannel channel, ChatModeChangeCause cause)` | Switch channel with an explicit cause |
| `sendMessage(Player sender, ChatChannel channel, String message)` | Send an unformatted message through `CLAN` or `ALLY`; `PUBLIC` is rejected |

`setChannel` and `sendMessage` return `OperationResult`. Full flow and moderation guidance
on the [Chat API](Chat-API.md) page.

## PendingRequestService

Read-only snapshots of pending invitations and requests. The returned collections are
snapshots of immutable records (see
[Models and Threading](Models-and-Threading.md#pending-request-records)).

| Method | Returns |
|--------|---------|
| `getInvitesForPlayer(UUID playerUuid)` | `Collection<ClanInvite>` a player has received |
| `getJoinRequestsForClan(UUID clanId)` | `Collection<ClanJoinRequest>` pending for a clan |
| `getJoinRequestsByPlayer(UUID playerUuid)` | `Collection<ClanJoinRequest>` a player has sent |
| `getAllianceRequestsForClan(UUID clanId)` | `Collection<ClanAllianceRequest>` incoming to a clan |
| `getAllianceRequestsFromClan(UUID clanId)` | `Collection<ClanAllianceRequest>` sent by a clan |

## OperationResult and OperationStatus

`OperationResult` is the return type of every mutation on `ClanService` and the mutating
methods on `ChatService`.

| Member | Purpose |
|--------|---------|
| `getStatus()` | The `OperationStatus` outcome code |
| `isSuccess()` | `true` when the status is `SUCCESS` |
| `getDetails()` | Unmodifiable `Map<String, String>` of machine-readable details |
| `getDetail(String key)` | A single detail value, or `null` |

Details carry optional machine-readable context such as `limit` or `remainingSeconds`,
depending on the status.

`OperationStatus` values (stable, non-localized codes):

| Status | Meaning |
|--------|---------|
| `SUCCESS` | The operation applied |
| `CANCELLED` | A listener cancelled the backing event |
| `FEATURE_DISABLED` | The relevant `ClanFeature` is off |
| `PLAYER_NOT_FOUND` | Target player is unknown |
| `CLAN_NOT_FOUND` | Target clan is unknown |
| `NO_CLAN` | The actor is not in a clan |
| `ALREADY_IN_CLAN` | The target is already in a clan |
| `NOT_MEMBER` | The target is not a member of the clan |
| `NOT_OWNER` | The actor is not the clan owner |
| `NOT_ALLOWED` | The actor lacks the required permission |
| `ALREADY_EXISTS` | The thing being created already exists |
| `NOT_FOUND` | The referenced item does not exist |
| `LIMIT_REACHED` | A configured limit was hit (see the `limit` detail) |
| `INVALID_INPUT` | An argument failed validation |
| `SAME_VALUE` | The new value matches the current one |
| `COOLDOWN` | A cooldown is active (see `remainingSeconds`) |
| `ECONOMY_UNAVAILABLE` | No economy provider is available |
| `INSUFFICIENT_FUNDS` | Not enough money for a bank operation |
| `FAILED` | A generic failure |

```java
OperationResult r = clans.deposit(actor, 500.0);
if (r.getStatus() == OperationStatus.LIMIT_REACHED) {
    String limit = r.getDetail("limit");
    actor.sendMessage("Bank limit reached" + (limit != null ? " (" + limit + ")" : "") + ".");
}
```

See [Models and Threading](Models-and-Threading.md) for why the services are preferred
over the deprecated model setters and for the threading rules that apply when you call
them.
