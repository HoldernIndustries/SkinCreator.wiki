# Commands

`/skincreator` shows all commands the player has permission for. Aliases: `/sc`, `/SkinCreator`, `/Skincreator`.

| Command | Description | Permission |
|---|---|---|
| `/skincreator edit` | Sends a link to the skin editor. The link can be used once. | `skin.command.edit` |
| `/skincreator choose` | Opens the wardrobe with all of the player's skins | `skin.command.choose` |
| `/skincreator reset` | Removes the custom skin and gives the player their normal Minecraft skin again | `skin.command.reset` |
| `/skincreator default` | Gives the player the server's [default skin](Default-Skin) again after a reset | `skin.command.default` |
| `/skincreator applyconfig <code>` | Sets up this server with a setup code from the Dashboard and connects it, without a restart. In the console: `sc applyconfig <code>` | `skin.command.applyconfig` |

Every player command can also be used for another player, for example `/skincreator edit <player>`. This needs the permission with `.other`, e.g. `skin.command.edit.other`. From the console, only the commands with a player name and `applyconfig` work.

A player's skins are available on all servers of your tenant.
