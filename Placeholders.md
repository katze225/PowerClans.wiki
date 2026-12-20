# Placeholders (PlaceholderAPI)

The plugin registers the `powerclans` expansion.

| Placeholder | Description |
|---|---|
| `%powerclans_clan_name%` | Player's clan name |
| `%powerclans_clan_name_colored%` | Clan name with colored prefix |
| `%powerclans_clan_chat_name_colored%` | Chat name format from `config.yml` |
| `%powerclans_clan_level%` | Clan level |
| `%powerclans_clan_points%` | Clan points |
| `%powerclans_clan_balance%` | Clan bank balance |
| `%powerclans_clan_kills%` | Clan kills |
| `%powerclans_clan_deaths%` | Clan deaths |
| `%powerclans_clan_color%` | Clan prefix color |
| `%powerclans_pvp_status%` | Clan PvP status (`true`/`false`) |
| `%powerclans_top_kills_<1-10>_name%` | Clan name from the kills top |
| `%powerclans_top_kills_<1-10>_count%` | Kills count from the top |
| `%powerclans_top_levels_<1-10>_name%` | Clan name from the level top |
| `%powerclans_top_levels_<1-10>_count%` | Level from the top |

If there is no clan, the value from `settings.placeholders.not-found` is returned.

Examples:

```
%powerclans_clan_name_colored% %player_name%: hello
Top-1 by kills: %powerclans_top_kills_1_name% (%powerclans_top_kills_1_count%)
```
