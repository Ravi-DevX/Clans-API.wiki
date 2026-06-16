# Events

All events live in `com.shyamstudio.clans.api.event`, extend `org.bukkit.event.Event`,
and implement `Cancellable`. Listen to them like any Bukkit event.

## Registering a listener

```java
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(new ClanListener(), this);
    }
}
```

```java
import com.shyamstudio.clans.api.event.*;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class ClanListener implements Listener {

    @EventHandler
    public void onCreate(ClanCreateEvent event) {
        if (event.getTag().equalsIgnoreCase("staff")) {
            event.setCancelled(true); // reserve this tag
        }
    }
}
```

> Every event is cancellable. Cancelling stops the action before it happens.

---

## Event catalogue

### `ClanCreateEvent`
A player is creating a clan.
| Accessor | Type |
|----------|------|
| `getPlayer()` | `Player` |
| `getTag()` | `String` |

### `ClanDisbandEvent`
A clan is being disbanded.
| Accessor | Type |
|----------|------|
| `getPlayer()` | `Player` |
| `getClan()` | `ClanProfile` |
| `getReason()` | `Reason` (`LEADER_DISBAND`, `ADMIN_FORCE_DISBAND`) |

### `PlayerJoinClanEvent`
A player is joining a clan.
| Accessor | Type |
|----------|------|
| `getUser()` | `UserProfile` |
| `getClan()` | `ClanProfile` |

### `PlayerLeaveClanEvent`
A player is leaving a clan (leave, kick, or disband).
| Accessor | Type |
|----------|------|
| `getPlayerUuid()` | `UUID` |
| `getPlayerName()` | `String` |
| `getClan()` | `ClanProfile` |
| `getReason()` | `Reason` (`LEAVE`, `KICKED`, `CLAN_DISBANDED`) |

### `ClanAllyChangeEvent`
An alliance is forming or breaking.
| Accessor | Type |
|----------|------|
| `getClanA()` | `ClanProfile` |
| `getClanB()` | `ClanProfile` |
| `getAction()` | `Action` (`ALLY`, `UNALLY`) |

### `ClanBankTransactionEvent`
A bank deposit or withdrawal.
| Accessor | Type |
|----------|------|
| `getPlayer()` | `Player` |
| `getClan()` | `ClanProfile` |
| `getAmount()` | `double` |
| `getTransactionType()` | `TransactionType` (`DEPOSIT`, `WITHDRAW`) |

### `ClanRoleChangeEvent`
A member is promoted or demoted. The new role is **mutable** — call `setNewRole(...)` to override.
| Accessor | Type |
|----------|------|
| `getClan()` | `ClanProfile` |
| `getMember()` | `MemberProfile` |
| `getOldRole()` | `RoleProfile` |
| `getNewRole()` / `setNewRole(RoleProfile)` | `RoleProfile` |
| `getSender()` | `CommandSender` |

### `ClanRenameEvent`
A clan's tag or name is changing. Both `newTag` and `newName` are mutable.
| Accessor | Type |
|----------|------|
| `getClan()` | `ClanProfile` |
| `getOldTag()` / `getNewTag()` / `setNewTag(String)` | `String` |
| `getOldName()` / `getNewName()` / `setNewName(String)` | `String` |
| `isTagChange()` / `isNameChange()` | `boolean` |
| `getSender()` | `CommandSender` *(nullable)* |

### `ClanHomeTeleportEvent`
A player is teleporting to the clan home.
| Accessor | Type |
|----------|------|
| `getPlayer()` | `Player` |
| `getClan()` | `ClanProfile` |
| `getHomeLocation()` | `Location` |

### `ClanHomeUpdateEvent`
The clan home is being set or deleted.
| Accessor | Type |
|----------|------|
| `getClan()` | `ClanProfile` |
| `getOldLocation()` / `getNewLocation()` | `Location` *(nullable)* |
| `getAction()` | `Action` (`SET`, `DELETE`) |
| `getSender()` | `CommandSender` |

### `ClanChestOpenEvent`
A player is opening the clan chest.
| Accessor | Type |
|----------|------|
| `getPlayer()` | `Player` |
| `getClan()` | `ClanProfile` |

---

## Examples

**Welcome message on join:**
```java
@EventHandler
public void onJoin(PlayerJoinClanEvent event) {
    Player p = Bukkit.getPlayer(event.getUser().getUuid());
    if (p != null) {
        p.sendMessage("Welcome to " + event.getClan().getDisplayName() + "!");
    }
}
```

**Log every bank transaction:**
```java
@EventHandler
public void onBank(ClanBankTransactionEvent event) {
    getLogger().info(event.getPlayer().getName() + " "
            + event.getTransactionType() + " " + event.getAmount()
            + " (" + event.getClan().getTag() + ")");
}
```

**Tax deposits 5% by reducing the recorded amount? Cancel & re-route instead:**
```java
@EventHandler
public void onAlly(ClanAllyChangeEvent event) {
    if (event.getAction() == ClanAllyChangeEvent.Action.ALLY) {
        Bukkit.broadcastMessage(event.getClanA().getTag()
                + " and " + event.getClanB().getTag() + " are now allies!");
    }
}
```

See also: **[Models](Models)** · **[Examples](Examples)**
