# Developer API

Main class: `me.katze.powerclans.api.PowerClansAPI`. There is a single instance:

```java
PowerClansAPI api = PowerClansAPI.getInstance();
```

In your plugin.yml:

```yaml
depend: [PowerClans]     # or softdepend
```

## Methods

### Player clan

```java
String clan = api.getPlayerClan("Steve");        // clan name or null
boolean inClan = api.isPlayerInClan("Steve");
boolean owner = api.isClanOwner("Steve");
boolean same = api.arePlayersInSameClan("Steve", "Alex");
```

Overloads with `UUID` and `Player` are available.

### Members

```java
List<String> members = api.getClanMembers("Steve");   // null if not in a clan
int count = api.getClanMemberCount("ClanName");
```

### Clan

```java
int level = api.getClanLevel("ClanName");
long balance = api.getClanBalance("ClanName");
String owner = api.getClanOwner("ClanName");
List<String> all = api.getAllClans();
int total = api.getTotalClansCount();
```

### Player shortcuts

```java
api.getClanLevelByPlayer("Steve");
api.getClanBalanceByPlayer("Steve");
api.getClanMemberCountByPlayer("Steve");
api.getClanOwnerByPlayer("Steve");
```

## Events

All events extend `ClanEvent` (implements `Cancellable`, has `getClanName()`).

| Event | When | Extra methods |
|---|---|---|
| `ClanCreateEvent` | Clan created | `getOwner()` |
| `ClanDeleteEvent` | Clan deleted | `getDeleter()` |
| `ClanJoinEvent` | Player joined | `getPlayer()` |
| `ClanLeaveEvent` | Player left | `getPlayer()` |

```java
@EventHandler
public void onCreate(ClanCreateEvent event) {
    if (event.getOwner().getName().equals("BadGuy")) {
        event.setCancelled(true);
    }
}
```

## Notes

- Methods work with the plugin's in-memory cache, so reading is cheap, but don't modify data from async threads.
- If the plugin is disabled or not loaded, check `Bukkit.getPluginManager().isPluginEnabled("PowerClans")` first.
- The API package is stable within 1.x, signatures won't change in minor releases.
