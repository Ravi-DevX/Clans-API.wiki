# Extensions

The Extensions API lets another plugin add a small, owner-controlled integration to the
existing Clans command and menu system. It is useful for server-specific clan commands,
menus, and other addon features.

Extensions are optional. A server using only the normal Clans features does not need to
register anything, and an addon can continue to use the normal Clans services without
using the extension registry.

## Getting the service

The service is available from `ClansAPI`:

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.service.ClansExtensionService;

ClansExtensionService extensions = ClansAPI.get().getExtensionService();
```

The API artifact is compile-only. The running Clans plugin supplies the implementation.
Declare Clans as a dependency or soft-dependency in `plugin.yml`, and handle an older
runtime if your addon supports more than one Clans API version.

## Subcommands

Use `registerSubcommand` to add an addon-owned `/clan <name>` command. Clans handles the
root command routing and calls the registered handler when the name or one of its aliases
matches.

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.extension.ClanCommandContext;
import com.shyamstudio.clans.api.extension.ClanSubcommand;
import com.shyamstudio.clans.api.extension.ExtensionRegistration;
import com.shyamstudio.clans.api.result.OperationResult;

import java.util.List;
import java.util.Set;

ExtensionRegistration registration = ClansAPI.get()
        .getExtensionService()
        .registerSubcommand(this, new ClanSubcommand() {
            @Override
            public String name() {
                return "panel";
            }

            @Override
            public Set<String> aliases() {
                return Set.of("info");
            }

            @Override
            public String permission() {
                return "myaddon.panel";
            }

            @Override
            public OperationResult execute(ClanCommandContext context) {
                context.player().sendMessage("Opening the addon panel...");
                return OperationResult.success();
            }

            @Override
            public List<String> suggest(ClanCommandContext context) {
                return List.of("status", "list", "help");
            }
        });
```

### Command context

`ClanCommandContext` is an immutable record containing:

| Method | Value |
| --- | --- |
| `player()` | The player who ran the command |
| `label()` | The command label used for `/clan` |
| `subcommand()` | The matched addon subcommand |
| `arguments()` | An immutable copy of the remaining arguments |

`ClanSubcommand#permission()` is a Bukkit permission. Clans checks it before dispatching
the command. It does not replace addon-specific authorization. If an operation requires a
clan, a role, or a feature permission, the addon must check that condition again before
performing the operation.

Suggestions must be fast and non-blocking. Do not query SQL, Redis, HTTP services, or the
filesystem from `suggest`. Keep suggestions in memory or return an empty list while an
asynchronous refresh is in progress.

## Menu actions

Use `registerMenuAction` when a Clans menu is configured to dispatch an addon action ID:

```java
ExtensionRegistration menuRegistration = ClansAPI.get()
        .getExtensionService()
        .registerMenuAction(this, "OPEN_ADDON_PANEL", context -> {
            context.player().sendMessage("Opening the addon panel...");
            return OperationResult.success();
        });
```

`ClanMenuActionContext` contains:

| Method | Value |
| --- | --- |
| `player()` | The player who clicked the action |
| `menuId()` | The configured Clans menu identifier |
| `clanId()` | The relevant clan ID, or `null` when no clan is associated |
| `attributes()` | An immutable string attribute map supplied by the menu |

Registering an action does not add a new item to a menu automatically. The menu must
already contain an action that references the same ID. This keeps the visual layout and
text under the server owner's normal menu configuration.

An addon can also return a player to the normal Clans menu destination:

```java
boolean accepted = ClansAPI.get().getExtensionService().openClanMenu(player);
```

`true` means Clans accepted the request for scheduling on the player's owning thread. It
does not mean that the inventory is already visible when the method returns.

## Registration lifecycle

Every registration is owned by the `Plugin` passed to the registration method. Keep the
returned handle and unregister it during shutdown:

```java
private ExtensionRegistration registration;

@Override
public void onDisable() {
    if (registration != null) {
        registration.unregister();
        registration = null;
    }
}
```

`unregister()` is idempotent. Clans also removes registrations automatically when the
owning plugin disables, which protects the command and menu registry from stale addon
entries. Explicit cleanup is still recommended for reload-safe startup rollback and
feature toggles.

Names and action IDs are validated and collision-checked. A failed registration throws
an `IllegalArgumentException` for invalid or conflicting values, and an
`IllegalStateException` when the owner plugin is already disabled.

## Startup and compatibility

The extension registry may be obtained during Clans bootstrap, so registration itself does
not require the gameplay runtime to be ready. Queries and gameplay services should wait
for `ClansReadyEvent` or check `ClansAPI#isReady()`.

The extension getter is a default API method. An addon that supports older Clans releases
should check `ClansAPI#getApiVersion()` and handle `UnsupportedOperationException` or
`LinkageError` when it intentionally runs without the 1.2.0 extension service.

## Threading

Clans supports Paper and Folia. Keep handlers short and follow the thread rules of the
services they call. Player and inventory operations must run on the player's owning
thread. Storage or network work belongs in an asynchronous task, with the result sent
back to the correct player thread before touching Bukkit state.

Do not block a command handler or suggestion callback on database or network work. Copy
the immutable context values before starting asynchronous work if they are needed later.

See [Models and Threading](Models-and-Threading), [Events](Events), and
[Services](Services) for the rest of the public API contract.
