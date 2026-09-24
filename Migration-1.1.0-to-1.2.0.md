# Migration 1.1.0 to 1.2.0

API 1.2.0 adds startup readiness, addon extension hooks, and the public clan-shield
integration points while keeping the existing 1.1.0 contract usable.

## Dependency update

Change the compile-only dependency to `1.2.0`:

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.Ravi-DevX:Clans-API:1.2.0")
}
```

Keep Clans as a `depend` or `softdepend` entry in `plugin.yml`. The API classes are
provided by the Clans plugin at runtime and must not be bundled into the addon jar.

## Compatibility

There are no removals from the 1.1.0 public contract in 1.2.0. Existing clan lookups,
services, events, models, and chat integrations can continue to be used as before.

The new service and readiness accessors are default interface methods. An addon that
supports both 1.1.0 and 1.2.0 should check the runtime API version before linking to a
1.2.0-only accessor and handle an older runtime gracefully:

```java
ClansAPI api = ClansAPI.get();
if ("1.2.0".equals(api.getApiVersion())) {
    // It is safe to use the 1.2.0 additions here.
}
```

Do not use an exhaustive `switch` over `ClanFeature` or `ClanPrivilege` without a
`default` branch. 1.2.0 adds new enum values and future releases may add more.

## Wait for Clans readiness

Clans can finish licensed storage startup asynchronously. The API provider may already
exist while gameplay data is still loading. Use `ClansAPI#isReady()` before queries or
mutations, or initialize the integration from `ClansReadyEvent`:

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.event.ClansReadyEvent;
import org.bukkit.Bukkit;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public final class ClansReadyListener implements Listener {

    @EventHandler
    public void onClansReady(ClansReadyEvent event) {
        ClansAPI api = event.getApi();
        // Register gameplay listeners or start work that needs loaded clan data.
        Bukkit.getLogger().info("Clans API " + api.getApiVersion() + " is ready");
    }
}
```

`ClansReadyEvent` may be asynchronous on some server implementations. Keep the handler
thread-safe and schedule player, inventory, or other thread-confined Bukkit operations on
the appropriate owning thread.

## Addon extensions

The new `ClansExtensionService` is available through
`ClansAPI#getExtensionService()`. It supports:

- owner-scoped `/clan <subcommand>` registrations;
- owner-scoped menu action handlers;
- idempotent registration handles for explicit cleanup; and
- automatic cleanup when the owning addon disables.

See [Extensions](Extensions) for the complete command context, menu context, validation,
permission, lifecycle, and Paper/Folia threading rules.

An addon should unregister its handles in `onDisable`, even though Clans also cleans them
up automatically. Do not intercept `PlayerCommandPreprocessEvent` or modify Bukkit's
command map to add a Clans subcommand.

## Clan shield integration

The following 1.2.0 additions expose the optional clan-shield feature to integrations:

- `ClanFeature.CLAN_SHIELD` identifies the runtime feature switch.
- `ClanPrivilege.USE_CLAN_SHIELD` identifies the role permission.
- `ClanShieldDeliveryMode` describes whether a held shield is updated or a new shield is
  given.
- `ClanShieldApplyEvent` can cancel delivery or replace the prepared shield before the
  payment and inventory changes are applied.

The event provides the player, clan, delivery mode, original shield, resulting shield, and
price. Always treat the event as potentially asynchronous and check the event's threading
state before touching Bukkit state outside the event fields.

## Stable clan IDs

`ClanProfile#getClanId()` is the permanent identity of a clan while that clan exists. A
rename or ownership transfer does not change the ID, so integrations should store the
clan ID rather than using the display name or owner UUID as a key.

When a clan is disbanded, that identity no longer exists. A later clan must be treated as
a new clan even if it reuses the same name or owner account.

## Recommended upgrade checklist

1. Change the compile-only API dependency to `1.2.0`.
2. Keep the API out of the final addon jar.
3. Check `ClansProvider.isAvailable()` when Clans is optional.
4. Wait for `ClansReadyEvent` before reading or changing gameplay data during startup.
5. Add a default branch to switches over feature and privilege enums.
6. Use `getExtensionService()` only after confirming that the runtime supports 1.2.0.
7. Unregister extension handles during addon shutdown.
8. Follow the Paper/Folia threading guidance in [Models and Threading](Models-and-Threading).

For the full API surface, see [Home](Home), [Events](Events), [Services](Services), and
[Extensions](Extensions).
