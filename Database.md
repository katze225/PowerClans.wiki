# Database

```yaml
settings:
  database:
    type: SQLite # or MySQL
    address: 0.0.0.0 # MySQL, host:port allowed
    database: "my_database"
    user: "root"
    password: "123qwerty"
```

- SQLite: `plugins/PowerClans/database.db`, no setup needed.
- MySQL (5.7+ / 8+): DB must exist; driver is shaded, `allowPublicKeyRetrieval` is already set. Needs table and trigger perms (without `TRIGGER` starts with a warning).

Tables:
- `clans`: `id`, `name`, `owner`, `zam`, `base`, `chest`, `kills`, `deaths`, `pvp`, `balance`, `additional_points`, `prefix_color`
- `players`: `id`, `name`, `kills`, `deaths`, `mob_kills`, `block_breaks`, `block_placed`, `glow_color`, `clan_id`
- `items`: `name`, `item`

SQL/triggers are generated per dialect. Saving runs on `save-data-delay` and shutdown. No SQLite <-> MySQL migrator.
