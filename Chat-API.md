# Chat API

Clans runs its own clan and ally chat channels on top of the platform chat system. This
page covers the chat channel model, the chat events, and how a moderation plugin should
integrate.

## Channels

`com.shyamstudio.clans.api.option.ChatChannel` has three values:

| Value | Meaning |
|-------|---------|
| `PUBLIC` | Normal server chat; not routed through a private Clans channel |
| `CLAN` | Messages delivered to the sender's clan members |
| `ALLY` | Messages delivered to the sender's clan and its allied clans |

Read a player's effective channel with either accessor:

```java
ChatChannel channel = api.getChatChannel(playerUuid);
// or, through the service:
ChatChannel same = api.getChatService().getChannel(playerUuid);
```

Disabled channels are reported as `PUBLIC`.

## ChatService

`ChatService` reads and controls channel state and can deliver messages. See
[Services](Services.md) for the full method table. The essentials:

```java
ChatService chat = api.getChatService();

// Read the effective channel.
ChatChannel channel = chat.getChannel(player.getUniqueId());

// Switch a player's channel (default cause is ChatModeChangeCause.API).
chat.setChannel(player, ChatChannel.CLAN);
chat.setChannel(player, ChatChannel.ALLY, ChatModeChangeCause.COMMAND);

// Send an unformatted message through CLAN or ALLY. PUBLIC is not accepted.
OperationResult result = chat.sendMessage(player, ChatChannel.CLAN, "hello clan");
```

`sendMessage` rejects `ChatChannel.PUBLIC` and returns an `OperationResult`; check
`isSuccess()` and inspect the `OperationStatus` when it fails.

## Chat events

### ClanChatMessageEvent and AllyChatMessageEvent

Both are fired before a message is delivered, both are `Cancellable`, and both expose the
same mutable surface.

| Accessor | Notes |
|----------|-------|
| `getPlayer()` | The sender |
| `getClan()` | The sender's clan |
| `getChannel()` | `CLAN` for the clan event, `ALLY` for the ally event |
| `getSource()` | `ChatMessageSource`: TOGGLED_MODE, COMMAND, SHORTCUT, API |
| `getMessage()` / `setMessage(String)` | Plain-text message; **mutable**. Blank values are rejected with `IllegalArgumentException` |
| `getRecipients()` | The **mutable** recipient `Set<UUID>` used for delivery |
| `setRecipients(Set<UUID>)` | Replaces the recipient set with a defensive copy |
| `isCancelled()` / `setCancelled(boolean)` | Cancel delivery entirely |

```java
@EventHandler
public void onClanChat(ClanChatMessageEvent event) {
    // The event may be async; check before touching thread-confined Bukkit state.
    String cleaned = filter(event.getMessage());
    if (cleaned.isBlank()) {
        event.setCancelled(true);
        return;
    }
    event.setMessage(cleaned);

    // Drop muted recipients.
    event.getRecipients().removeIf(uuid -> isMuted(uuid));
}
```

### ClanChatModeChangeEvent

Fired before a player's active channel changes. It is `Cancellable`; cancelling keeps the
old channel. Listeners may replace the proposed channel with `setNewChannel(ChatChannel)`.

| Accessor | Notes |
|----------|-------|
| `getPlayer()` | The player |
| `getOldChannel()` | Channel before the change |
| `getNewChannel()` / `setNewChannel(ChatChannel)` | Proposed channel; **mutable** |
| `getCause()` | `ChatModeChangeCause`: COMMAND, MENU, API, FEATURE_DISABLED, CLAN_LEFT, PLUGIN_RELOAD |
| `isCancelled()` / `setCancelled(boolean)` | Cancel the switch |

## Moderation integration and the ordering caveat

When a player has a private channel or prompt active, Clans **cancels the underlying
platform chat event** and delivers the message through its own channel instead. A
moderation plugin that only inspects the raw platform chat event will therefore miss clan
and ally traffic.

Integrate one of these ways instead:

- Read the Clans channel with `ClansAPI.getChatChannel(uuid)` or
  `ChatService.getChannel(uuid)` and branch on it, or
- Key your moderation off `ClanChatMessageEvent`, `AllyChatMessageEvent`, and
  `ClanChatModeChangeEvent`.

```java
@EventHandler
public void onAllyChat(AllyChatMessageEvent event) {
    if (containsBannedWord(event.getMessage())) {
        event.setCancelled(true);
        return;
    }
    event.setMessage(sanitize(event.getMessage()));
}
```

Because these events can fire asynchronously, follow the threading rules in
[Models and Threading](Models-and-Threading.md): check `isAsynchronous()` before touching
thread-confined Bukkit state, and call services from the main / owning thread.

## Related option enums

- `ChatChannel` - PUBLIC, CLAN, ALLY.
- `ChatMessageSource` - TOGGLED_MODE, COMMAND, SHORTCUT, API.
- `ChatModeChangeCause` - COMMAND, MENU, API, FEATURE_DISABLED, CLAN_LEFT, PLUGIN_RELOAD.

See [Events](Events.md) for how the chat events sit alongside the rest of the event set.
