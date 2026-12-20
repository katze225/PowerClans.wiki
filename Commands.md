# Commands and permissions

Main command: `/clan` (aliases: `/clans`, `/powerclans`).

## For players

| Command | Description | Permission |
|---|---|---|
| `/clan help` | Command list | `powerclans.help` |
| `/clan menu` | Open the clan menu | `powerclans.menu` |
| `/clan create <name>` | Create a clan | `powerclans.create` |
| `/clan invite <player>` | Invite a player | `powerclans.invite` |
| `/clan accept <clan>` | Accept an invite | `powerclans.accept` |
| `/clan leave` | Leave the clan | `powerclans.leave` |
| `/clan kick <player>` | Kick a member | `powerclans.kick` |
| `/clan delete` | Delete the clan (`/clan delete accept`) | `powerclans.delete` |
| `/clan info [clan]` | Clan info | `powerclans.info` |
| `/clan member [player]` | Player info | `powerclans.member` |
| `/clan members` | Member list | `powerclans.members` |
| `/clan pvp` | Toggle clan PvP | `powerclans.pvp` |
| `/clan chat <message>` | Write to clan chat | `powerclans.chat` |
| `/clan base` | Teleport to the clan base | `powerclans.base` |
| `/clan setbase` | Set the clan base | `powerclans.setbase` |
| `/clan delbase` | Delete the clan base | `powerclans.delbase` |
| `/clan chest` | Open the clan chest | `powerclans.chest` |
| `/clan balance` | Clan bank balance | `powerclans.balance` |
| `/clan deposit <amount>` | Deposit into the bank | `powerclans.deposit` |
| `/clan withdraw <amount>` | Withdraw from the bank | `powerclans.withdraw` |
| `/clan setZam <player>` | Appoint a deputy | `powerclans.setZam` |
| `/clan removeZam` | Remove the deputy | `powerclans.removeZam` |
| `/clan setLeader <player>` | Transfer ownership | `powerclans.setLeader` |
| `/clan setglow <color>` | Teammate armor glow color | `powerclans.setglow` |
| `/clan prefixColor` | Choose the clan prefix color | `powerclans.prefixColor` |
| `/clan top [kills\|level]` | Top clans | `powerclans.top` |

Some commands are available to the deputy — configure them in `config.yml` under `settings.ranks.zam.permissions`.

## Admin commands

Permission: `powerclans.admin`

| Command | Description |
|---|---|
| `/clan admin reload` | Reload configs |
| `/clan admin chest <clan>` | Open a clan chest |
| `/clan admin delete <clan>` | Delete a clan |
| `/clan admin balance <clan>` | Show clan balance |
| `/clan admin base <clan>` | Teleport to a clan base |
| `/clan admin withdraw <clan> <amount>` | Withdraw from the clan bank |
| `/clan admin deposit <clan> <amount>` | Deposit into the clan bank |
| `/clan admin addPoints <clan> <amount>` | Add clan points |
| `/clan admin addCustomItem <name>` | Add the held item to the custom items database |
| `/clan admin removeCustomItem <name>` | Remove a custom item |
| `/clan admin customItemList` | List custom items |
| `/clan admin getCustomItem <name>` | Give yourself a custom item |
