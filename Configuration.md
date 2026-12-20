# Configuration

All files are in `plugins/PowerClans/`:

- `config.yml` — main settings and all messages
- `levels.yml` — clan levels
- `menus.yml` — menus (`/clan menu`, tops, color pickers, etc.)
- `command_lang.yml` — ACF texts (argument errors etc.)

After editing configs run `/clan admin reload`.

## config.yml

### settings

| Key | Description |
|---|---|
| `clan-cost` | Clan creation cost (0 — free) |
| `save-data-delay` | How often data is saved to the database, seconds |
| `disabled-worlds` | Worlds where leveling and PvP protection are disabled |
| `broadcast.create` / `broadcast.delete` | Global messages on clan create/delete |
| `base.cooldown` | `/clan base` cooldown, seconds |
| `default.pvp` | PvP in a clan right after creation |
| `clan-name.min` / `max` | Clan name length |
| `clan-name.allow-cyrillic` | Allow Cyrillic in clan names |
| `clan-name.bad-words` | Forbidden words in clan names |
| `setglow.clan` | `true` — glow color for the whole clan, `false` — per player |
| `clan-chat.enabled` / `symbol` / `cooldown` / `bad-words` | Clan chat settings. Empty `symbol` disables chat prefix mode |
| `bank.min-action` / `max-action` | Min/max deposit and withdraw amount |
| `bank.multiplying.enabled` / `delay-seconds` | Hourly clan balance multiplying |
| `chest.title` / `size` / `block-item` / `block-item-type` / `blocked-items` | Clan chest: title, size, locked slot look and blocked items |
| `levels.add-kill` / `add-mob-kill` / `add-block-break` / `add-block-place` | Points per action (0 — disabled) |
| `levels.notify-cooldown` | Level-up notification cooldown (`-1`/`0` — off) |
| `levels.block-black-list` | Blocks that give no points |
| `levels.protection-kill.enabled` / `cooldown` | Protection against kill farming |
| `placeholders.not-found` | Value when a clan is not found |
| `placeholders.clan-chat-name.found` / `not-found` | Clan name format in chat (`{name}`) |
| `database.type` | `SQLite` or `MySQL` |
| `database.address` | Address (`host:port` allowed), `database`, `user`, `password` |
| `ranks.player.prefix` / `ranks.zam.prefix` / `ranks.owner.prefix` | Rank prefixes |
| `ranks.zam.permissions.*` | Deputy permissions: `invite`, `kick`, `pvp-change`, `clan-prefix`, `setglow`, `setbase`, `delbase`, `withdraw` |

Colors support `&` (legacy) and `&#FFFFFF` (hex).

### messages

Almost all player-facing text is in `messages:`. Placeholders like `{clan}`, `{player}`, `{level}`, `{balance}`, `{members}` are documented in comments inside `config.yml`.

## levels.yml

Levels are defined as `level-1`, `level-5`, ... `level-25`. Each one has:

- `need-points` — points needed for the level
- `max-members` — member limit
- `multiplying-percent` — hourly bank interest, percent
- `max-balance` — maximum bank balance
- `chest-slots` — unlocked clan chest slots
- `prefix-color` — prefix color unlocked at this level
- `rewards` — console commands on reaching the level (`{owner}`, `{clan}`, `{level}`); `[CUSTOM_ITEM] name` gives a custom item from the database into the clan chest

## menus.yml

Size, title and items of every menu (main menu, clan menu, members, top, prefix colors, armor glow).

## command_lang.yml

Messages used by ACF (wrong arguments, unknown subcommands, etc.).
