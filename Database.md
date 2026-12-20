# Database

```yaml
settings:
  database:
    type: SQLite   # or MySQL
    address: 0.0.0.0        # MySQL, host:port allowed
    database: "my_database"
    user: "root"
    password: "123qwerty"
```

**SQLite** — file `plugins/PowerClans/database.db`, nothing to install.

**MySQL** — 5.7+ / 8+, database must exist. Connector is bundled in the jar. `allowPublicKeyRetrieval` is already in the URL, MySQL 8 works out of the box. Needs table and trigger permissions; without `TRIGGER` the plugin starts with a warning.

Tables created on startup:
- `clans` — id, name, owner, zam, base, chest, kills, deaths, pvp, balance, additional_points, prefix_color
- `players` — id, name, kills, deaths, mob_kills, block_breaks, block_placed, glow_color, clan_id
- `items` — custom items (name, item)

SQL for tables and triggers is generated per dialect, switching type doesn't break anything.

Data is saved by timer (`save-data-delay`) and on disable. No importer between SQLite and MySQL.
