# PowerClans

A clan and guild management plugin for Minecraft servers (Paper / Spigot / Purpur 1.16.5 – 26.3).

## Features

- Clans: create, invite, kick, transfer ownership, deputies (zam)
- 25 clan levels with XP from kills, mobs, breaking and placing blocks
- Clan bank: deposit, withdraw, limits and hourly balance multiplying
- Shared clan chest with locked slots and item blacklist
- Clan base (`/clan base`) with a cooldown
- Friendly fire toggle for clan members
- Clan chat with cooldown and word filter
- Teammate armor glow (PacketEvents)
- GUI menus (`/clan menu`), prefixes and prefix colors
- Top clans by kills and level
- SQLite and MySQL
- Vault, PlaceholderAPI, PacketEvents
- API and events for other plugins

## Installation

1. Put the jar into `plugins/`.
2. Install **Vault** and an economy plugin (EssentialsX, CMI, etc.).
3. Start the server and edit `plugins/PowerClans/config.yml` if needed.

## Versions

| Server version | Java |
|---|---|
| 1.16.5 | 8–16 |
| 1.17 – 1.20.4 | 17+ |
| 1.21 – 26.3 | 21+ (25+ for 26.3) |

## Building

```bash
mvn clean package
```

The jar is written to `target/`.

## Pages

- [Commands and permissions](Commands)
- [Configuration](Configuration)
- [Placeholders](Placeholders)
- [Database](Database)
- [Developer API](Developer-API)
- [Building](Building)
