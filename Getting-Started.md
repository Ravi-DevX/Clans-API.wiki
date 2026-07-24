# Getting Started

This page covers adding the dependency, declaring Clans in your `plugin.yml`, and
obtaining the API instance safely.

## 1. Add the dependency

The API is published through [JitPack](https://jitpack.io). Always compile against it with
`compileOnly` (Gradle) or `provided` (Maven). The classes are supplied by the Clans plugin
at runtime, so bundling them causes classloader conflicts.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.Ravi-DevX:Clans-API:1.1.0")
}
```

### Gradle (Groovy DSL)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Ravi-DevX:Clans-API:1.1.0'
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.Ravi-DevX</groupId>
    <artifactId>Clans-API</artifactId>
    <version>1.1.0</version>
    <scope>provided</scope>
</dependency>
```

## 2. Declare Clans in plugin.yml

Declaring Clans as a dependency guarantees it loads and registers the API before your
plugin enables.

```yaml
name: MyPlugin
version: 1.0.0
main: com.example.MyPlugin
api-version: "1.21"

depend: [Clans]          # hard dependency - your plugin will not load without Clans
# or
softdepend: [Clans]      # optional - guard your calls with ClansProvider.isAvailable()
```

Use `depend` when Clans is required. Use `softdepend` when Clans is optional and guard
every access with `ClansProvider.isAvailable()`.

## 3. Obtain the API

`ClansAPI.get()` returns the registered instance and throws `IllegalStateException` if
Clans has not enabled yet. `ClansProvider.isAvailable()` tells you whether it is safe to
call.

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.ClansProvider;
import com.shyamstudio.clans.api.model.ClanProfile;

public final class MyPlugin extends org.bukkit.plugin.java.JavaPlugin {

    @Override
    public void onEnable() {
        if (!ClansProvider.isAvailable()) {
            getLogger().warning("Clans is not available; disabling Clans integration.");
            return;
        }

        ClansAPI api = ClansAPI.get();
        getLogger().info("Hooked into Clans API " + api.getApiVersion()
                + " (plugin " + api.getPluginVersion() + ")");
    }
}
```

With `depend: [Clans]` the load order is guaranteed, so the guard is optional but still
safe. With `softdepend` the guard is required.

## 4. Read some data

```java
ClansAPI api = ClansAPI.get();

ClanProfile clan = api.getClanByPlayer(player.getUniqueId());
if (clan != null) {
    player.sendMessage("You are in " + clan.getDisplayName()
            + " (rank #" + clan.getRank() + ")");
}
```

Lookup methods on `ClansAPI`:

| Method | Returns |
|--------|---------|
| `getClan(UUID clanId)` | Clan by its stable clan id, or `null` |
| `getClanByPlayer(UUID playerUuid)` | The player's clan, or `null` |
| `getClanByTag(String tag)` | Clan by tag (case-insensitive), or `null` |
| `getClanByName(String name)` | Clan by display name (case-insensitive), or `null` |
| `getUser(UUID playerUuid)` | The player's `UserProfile`, or `null` |
| `getChatChannel(UUID playerUuid)` | The player's effective `ChatChannel` |
| `getClans()` | All loaded clans (read-only view) |
| `getOnlineUsers()` | Tracked online users by UUID (read-only view) |
| `isFeatureEnabled(ClanFeature)` | Whether a feature is enabled at runtime |
| `getApiVersion()` / `getPluginVersion()` | Version metadata |
| `getClanService()` / `getChatService()` / `getPendingRequestService()` | The services |

The service getters are `default` methods that throw `UnsupportedOperationException` on an
implementation that predates them. Against a real 1.1.0+ Clans build they return the live
service. See [Services](Services.md).

## Next steps

- [Services](Services.md) to mutate clans safely.
- [Events](Events.md) to react to clan actions.
- [Chat API](Chat-API.md) for chat and moderation.
- [Models and Threading](Models-and-Threading.md) for the read model and Folia rules.
