# Database

The plugin supports SQLite (default) and MySQL. Settings in `config.yml`:

```yaml
settings:
  database:
    type: SQLite   # or MySQL
    address: 0.0.0.0        # MySQL only, port is allowed: 127.0.0.1:3306
    database: "my_database"
    user: "root"
    password: "123qwerty"
```

## SQLite

Stored in `plugins/PowerClans/database.db`. Nothing else to install.

## MySQL

- MySQL Connector/J is bundled into the jar, no extra libraries needed.
- Requires MySQL 5.7+ / 8+ and an existing database (`CREATE DATABASE ... CHARACTER SET utf8mb4`).
- The connection URL already includes `allowPublicKeyRetrieval=true`, so MySQL 8 with `caching_sha2_password` works.
- The user needs permissions to create tables and triggers. If the `TRIGGER` privilege is missing the plugin still starts, but logs a warning (clan counters won't be updated by the database).

## Schema

Tables are created automatically on first start:

- `clans` — id, name, owner, zam, base, chest, kills, deaths, pvp, balance, additional_points, prefix_color
- `players` — id, name, kills, deaths, mob_kills, block_breaks, block_placed, glow_color, clan_id
- `items` — custom items (name, item) used by level rewards and `/clan admin addCustomItem`

Table and trigger SQL is generated separately for SQLite and MySQL, so switching the database type doesn't break anything.

## Saving

- Data is saved by timer (`settings.save-data-delay`) and on plugin disable.
- On startup everything is loaded back from `clans`, `players`, `items`.

## Moving between SQLite and MySQL

There is no built-in importer. Usually it is easier to pick one database type and keep it. For manual migration copy all three tables.
