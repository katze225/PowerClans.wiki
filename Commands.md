# Commands and Permissions

## Player commands

| Command | Description | Permission |
| --- | --- | --- |
| `/clan help` | Command list | `powerclans.help` |
| `/clan menu` | Open clan menu | `powerclans.menu` |
| `/clan create <name>` | Create a clan | `powerclans.create` |
| `/clan invite <player>` | Invite a player | `powerclans.invite` |
| `/clan accept <clan>` | Accept invite | `powerclans.accept` |
| `/clan leave` | Leave clan | `powerclans.leave` |
| `/clan kick <player>` | Kick member | `powerclans.kick` |
| `/clan delete` | Delete clan (`/clan delete accept`) | `powerclans.delete` |
| `/clan info [clan]` | Clan info | `powerclans.info` |
| `/clan member [player]` | Player info | `powerclans.member` |
| `/clan members` | Member list | `powerclans.members` |
| `/clan pvp` | Toggle clan PvP | `powerclans.pvp` |
| `/clan chat <message>` | Clan chat | `powerclans.chat` |
| `/clan base` | Teleport to clan base | `powerclans.base` |
| `/clan setbase` | Set clan base | `powerclans.setbase` |
| `/clan delbase` | Delete clan base | `powerclans.delbase` |
| `/clan chest` | Open clan chest | `powerclans.chest` |
| `/clan balance` | Bank balance | `powerclans.balance` |
| `/clan deposit <amount>` | Deposit to bank | `powerclans.deposit` |
| `/clan withdraw <amount>` | Withdraw from bank | `powerclans.withdraw` |
| `/clan setZam <player>` | Set deputy | `powerclans.setZam` |
| `/clan removeZam` | Remove deputy | `powerclans.removeZam` |
| `/clan setLeader <player>` | Transfer leader | `powerclans.setLeader` |
| `/clan setglow <color>` | Teammate armor glow color | `powerclans.setglow` |
| `/clan prefixColor` | Prefix color | `powerclans.prefixColor` |
| `/clan top [kills\|level]` | Top clans | `powerclans.top` |

## Admin commands
Permission: `powerclans.admin`

| Command | Description |
| --- | --- |
| `/clan admin reload` | Reload configs |
| `/clan admin chest <clan>` | Open clan chest |
| `/clan admin delete <clan>` | Delete clan |
| `/clan admin balance <clan>` | Show balance |
| `/clan admin base <clan>` | Teleport to base |
| `/clan admin withdraw <clan> <amount>` | Withdraw from bank |
| `/clan admin deposit <clan> <amount>` | Deposit to bank |
| `/clan admin addPoints <clan> <amount>` | Add points |
| `/clan admin addCustomItem <name>` | Save held item to DB |
| `/clan admin removeCustomItem <name>` | Remove custom item |
| `/clan admin customItemList` | List custom items |
| `/clan admin getCustomItem <name>` | Give custom item |
