# Configuration

Files in `plugins/PowerClans/`: `config.yml`, `levels.yml`, `menus.yml`, `command_lang.yml`.
Reload: `/clan admin reload`.

## config.yml → settings

| Key | Description |
|---|---|
| `clan-cost` | Clan creation cost, 0 — free |
| `save-data-delay` | Save interval, seconds |
| `disabled-worlds` | Worlds with no leveling and PvP protection |
| `broadcast.create` / `delete` | Global create/delete messages |
| `base.cooldown` | `/clan base` cooldown, seconds |
| `default.pvp` | PvP on clan creation |
| `clan-name.min` / `max` | Name length |
| `clan-name.allow-cyrillic` | Allow Cyrillic in names |
| `clan-name.bad-words` | Forbidden words |
| `setglow.clan` | `true` — glow for whole clan, `false` — per player |
| `clan-chat.enabled` / `symbol` / `cooldown` / `bad-words` | Clan chat settings |
| `bank.min-action` / `max-action` | Min/max deposit and withdraw |
| `bank.multiplying.enabled` / `delay-seconds` | Hourly balance multiplying |
| `chest.*` | Clan chest title, size, locked slot item, blocked items |
| `levels.add-kill` / `add-mob-kill` / `add-block-break` / `add-block-place` | Points per action |
| `levels.notify-cooldown` | Level-up notification cooldown, `-1`/`0` — off |
| `levels.block-black-list` | Blocks that give no points |
| `levels.protection-kill.enabled` / `cooldown` | Anti kill-farm protection |
| `placeholders.*` | Fallback values and chat name format |
| `database.type` | `SQLite` or `MySQL` |
| `database.address` / `database` / `user` / `password` | Connection settings |
| `ranks.*.prefix` | Rank prefixes |
| `ranks.zam.permissions.*` | Deputy permissions |

Colors: `&` and `&#FFFFFF`.

`messages:` — all player-facing text, placeholders are documented in comments inside the file.

## levels.yml

Blocks `level-1` ... `level-25`:

- `need-points` — points for the level
- `max-members` — member limit
- `multiplying-percent` — hourly interest
- `max-balance` — bank limit
- `chest-slots` — unlocked chest slots
- `prefix-color` — prefix color unlocked
- `rewards` — console commands on level up (`{owner}`, `{clan}`, `{level}`), `[CUSTOM_ITEM] name` puts a custom item into the clan chest

## menus.yml

Titles, sizes and items of all menus.
