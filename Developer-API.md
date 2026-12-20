# Developer API

Entry point: `me.katze.powerclans.api.PowerClansAPI` (singleton).

```java
PowerClansAPI api = PowerClansAPI.getInstance();
```

`plugin.yml`:
```yaml
depend: [PowerClans] # or softdepend
```

## Methods

### Player
```java
String clan = api.getPlayerClan("Steve"); // name or null
boolean inClan = api.isPlayerInClan("Steve");
boolean owner = api.isClanOwner("Steve");
boolean same = api.arePlayersInSameClan("Steve", "Alex");
```
`UUID` and `Player` overloads exist.

### Members
```java
List<String> members = api.getClanMembers("Steve"); // null if not in clan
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

### Shortcuts by player
```java
api.getClanLevelByPlayer("Steve");
api.getClanBalanceByPlayer("Steve");
api.getClanMemberCountByPlayer("Steve");
api.getClanOwnerByPlayer("Steve");
```

## Events
Base class: `ClanEvent` (`Cancellable`, `getClanName()`).

| Event | Trigger | Extra |
| --- | --- | --- |
| `ClanCreateEvent` | Clan created | `getOwner()` |
| `ClanDeleteEvent` | Clan deleted | `getDeleter()` |
| `ClanJoinEvent` | Joined | `getPlayer()` |
| `ClanLeaveEvent` | Left | `getPlayer()` |

```java
@EventHandler
public void onCreate(ClanCreateEvent event) {
    if (event.getOwner().getName().equals("BadGuy")) {
        event.setCancelled(true);
    }
}
```
