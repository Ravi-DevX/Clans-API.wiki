# Getting Started

This guide takes you from zero to your first working call against the Clans API.

## 1. Add the dependency

The API is distributed through [JitPack](https://jitpack.io). Always use **`compileOnly`**
(Gradle) / **`provided`** (Maven) — the classes are supplied by the Clans plugin at runtime,
so bundling them would cause classloader conflicts.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.Ravi-DevX:Clans-API:1.0.0")
}
```

### Gradle (Groovy DSL)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.Ravi-DevX:Clans-API:1.0.0'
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
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

> Replace `1.0.0` with any released tag. You can also use a commit hash or
> `main-SNAPSHOT` to track the latest build.

## 2. Depend on the Clans plugin

So that Clans loads **before** your plugin (and the API is registered before your
`onEnable` runs), declare it in your `plugin.yml`:

```yaml
name: MyPlugin
main: com.example.MyPlugin
version: 1.0.0
api-version: '1.21'

depend: [Clans]          # hard dependency - your plugin won't enable without Clans
# or
softdepend: [Clans]      # optional - Clans loads first if present; guard your calls
```

- Use **`depend`** if your plugin is useless without Clans.
- Use **`softdepend`** if Clans is optional — then guard every call with
  `ClansProvider.isAvailable()` (see below).

## 3. Get the API instance

```java
import com.shyamstudio.clans.api.ClansAPI;

ClansAPI api = ClansAPI.get();
```

`ClansAPI.get()` returns the live instance, or throws `IllegalStateException` if Clans
has not registered the API yet (e.g. you called it too early, or Clans isn't installed).

If you used **`softdepend`**, guard it:

```java
import com.shyamstudio.clans.api.ClansAPI;
import com.shyamstudio.clans.api.ClansProvider;

if (ClansProvider.isAvailable()) {
    ClansAPI api = ClansAPI.get();
    // safe to use
}
```

## 4. Make your first call

```java
import com.shyamstudio.clans.api.model.ClanProfile;

ClanProfile clan = api.getClanByPlayer(player.getUniqueId());
if (clan != null) {
    player.sendMessage("Your clan: " + clan.getDisplayName());
    player.sendMessage("Members: " + clan.getAllMembers().size());
    player.sendMessage("Rank: #" + clan.getRank());
} else {
    player.sendMessage("You are not in a clan.");
}
```

## 5. (Optional) Listen to events

Register a listener like any other Bukkit listener — see the [Events](Events) page.

```java
getServer().getPluginManager().registerEvents(new MyClanListener(), this);
```

---

## Where to go next

- **[API Reference](API-Reference)** — every method on `ClansAPI`
- **[Models](Models)** — what you get back (`ClanProfile`, `UserProfile`, ...)
- **[Events](Events)** — react to clan actions
- **[Examples](Examples)** — practical recipes
- **[FAQ](FAQ)** — common errors
