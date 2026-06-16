# Examples

Practical, copy-paste recipes using only the public API. Each assumes you've added the
dependency and set up `plugin.yml` (see [Getting Started](Getting-Started)).

---

## Show a player their clan summary

```java
public void sendClanInfo(Player player) {
    ClansAPI api = ClansAPI.get();
    ClanProfile clan = api.getClanByPlayer(player.getUniqueId());
    if (clan == null) {
        player.sendMessage("You are not in a clan.");
        return;
    }

    player.sendMessage("Clan: " + clan.getDisplayName() + " [" + clan.getTag() + "]");
    player.sendMessage("Owner: " + clan.getOwner().getUsername());
    player.sendMessage("Members: " + clan.getAllMembers().size());
    player.sendMessage("Allies: " + clan.getAllyClans().size());
    player.sendMessage("Score: " + clan.getScore() + " (rank #" + clan.getRank() + ")");
    player.sendMessage("Bank: $" + clan.getBalance());
}
```

---

## Build a top-10 leaderboard

```java
import java.util.Comparator;

public void sendTop10(CommandSender sender) {
    ClansAPI api = ClansAPI.get();
    int[] i = {1};
    api.getClans().stream()
        .filter(c -> !c.isClosed())
        .sorted(Comparator.comparingDouble(ClanProfile::getScore).reversed())
        .limit(10)
        .forEach(c -> sender.sendMessage(
            (i[0]++) + ". " + c.getDisplayName() + " - " + c.getScore()));
}
```

---

## Check if two players are clan-mates or allies

```java
public boolean sameClanOrAllied(Player a, Player b) {
    ClansAPI api = ClansAPI.get();
    ClanProfile clanA = api.getClanByPlayer(a.getUniqueId());
    ClanProfile clanB = api.getClanByPlayer(b.getUniqueId());
    if (clanA == null || clanB == null) return false;

    return clanA.getClanId().equals(clanB.getClanId())  // same clan
            || clanA.isAlliedWith(clanB);               // or allied
}
```

Useful for custom friendly-fire, party systems, or team-based minigames.

---

## Read a player's combat stats

```java
import com.shyamstudio.clans.api.model.UserProfile;
import com.shyamstudio.clans.api.option.ProfileMetric;

public double killDeathRatio(Player player) {
    UserProfile user = ClansAPI.get().getUser(player.getUniqueId());
    if (user == null) return 0.0;

    int kills = user.getStatistic(ProfileMetric.KILLS);
    int deaths = user.getStatistic(ProfileMetric.DEATHS);
    return deaths == 0 ? kills : (double) kills / deaths;
}
```

---

## Gate a feature behind a clan privilege

```java
import com.shyamstudio.clans.api.model.MemberProfile;
import com.shyamstudio.clans.api.option.ClanPrivilege;

public boolean canEditFlag(Player player) {
    ClanProfile clan = ClansAPI.get().getClanByPlayer(player.getUniqueId());
    if (clan == null) return false;

    MemberProfile member = clan.getMember(player.getUniqueId());
    return member != null && member.hasPermission(ClanPrivilege.EDIT_FLAG);
}
```

---

## List a clan's members with their roles

```java
public void listMembers(CommandSender sender, String tag) {
    ClanProfile clan = ClansAPI.get().getClanByTag(tag);
    if (clan == null) {
        sender.sendMessage("No clan with tag " + tag);
        return;
    }

    clan.getAllMembers().forEach(m ->
        sender.sendMessage(m.getRole().getSymbol() + " " + m.getUsername()
                + " - " + m.getRole().getName()));
}
```

---

## Safe access when Clans is optional (softdepend)

```java
import com.shyamstudio.clans.api.ClansProvider;

public String clanTagOf(Player player) {
    if (!ClansProvider.isAvailable()) return "";        // Clans not installed
    ClanProfile clan = ClansAPI.get().getClanByPlayer(player.getUniqueId());
    return clan != null ? clan.getTag() : "";
}
```

---

## React to clan creation (event)

```java
import com.shyamstudio.clans.api.event.ClanCreateEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class TagFilter implements Listener {
    @EventHandler
    public void onCreate(ClanCreateEvent event) {
        String tag = event.getTag().toLowerCase();
        if (tag.contains("admin") || tag.contains("staff")) {
            event.setCancelled(true);
            event.getPlayer().sendMessage("That tag is reserved.");
        }
    }
}
```

See more events on the **[Events](Events)** page.

---

## Tips

- **Always null-check** lookups — players may not be in a clan, tags may not exist.
- Cache the `ClansAPI` reference if you call it a lot, but **don't cache `ClanProfile`
  objects long-term** — clans can be disbanded; re-query when you need fresh data.
- Use `RoleProfile#isHigherThan` for rank comparisons, never raw `getPriority()` numbers
  (see [Models](Models)).

Need something not covered here? Open an issue on the
[repo](https://github.com/Ravi-DevX/Clans-API/issues).
