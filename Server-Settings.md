# Server Settings

Open [Dashboard](https://dashboard.skin-creator.com) → *Servers* → your server. Changes apply without restarting the Minecraft server.

## Overview

| Setting | Description |
|---|---|
| **Name** | Name of the server in the Dashboard. Must be unique within your tenant. |
| **Licence** | The licence whose limits apply to this server, see [Plans and Limits](Plans-and-Limits) |
| **Server logo** | Shown in the skin editor. PNG or JPG, exactly 64×64 pixels. |
| **Default app language** | Language of the skin editor for players whose Minecraft language is not supported (English or German) |
| **Website** | Optional link to your website. The skin editor shows it as a home button. Without a website there is no home button. |

## Skins & packs

### Skin packs

Choose which skin packs players can use on this server:
- **Built-in packs:** Basic, Medieval and Modern
- **Custom packs:** your own packs, see [Custom Skin Packs](Custom-Skin-Packs)

### Skin settings

| Setting | Description |
|---|---|
| **Allow static skin uploads** | Players can upload their own skin file (64×64 PNG) instead of building a skin from parts. On by default. |
| **Max. skins per player** | How many skins a player can create. Default: 10. Can't be higher than the skin limit of your plan. |

A player's skins count across all servers of your tenant, because their skins are available on every server.

### Skin slot permissions

Give players with a certain permission a different number of skin slots, e.g.:

| Permission | Max. skins |
|---|---|
| `myserver.vip` | 20 |
| `myserver.premium` | 50 |

If a player has several of these permissions, the highest number counts. It can also be lower than the default, e.g. to limit guests. Give the permissions to your players in your permission plugin, see [Permissions](Permissions#skin-parts-and-skin-slots).

### Default skin

See [Default Skin](Default-Skin).

## Plugin & setup

- **Plugin download** and setup steps
- **Create setup code:** shows the command `sc applyconfig <code>` that connects the plugin without copying any values or restarting (plugin 1.5.4 or newer). The code works once and for 30 minutes. Only admins and owners can create codes.
- **Copy config** (under *Enter manually instead*): copies `Server_Id`, `Licence_Id` and `Server_Secret` for the [config.yml](Configuration)
- **Connection status:** *Connected* or *Not connected*, updated automatically
- **Server secret:** *Regenerate* creates a new secret. The old one stops working immediately; enter the new one in the `config.yml` and restart the server.

## Sessions

The current and recent connections of the plugin: address, start, last heartbeat.

## Delete server

At the bottom of the overview, in the danger zone. The server's settings and its default skin are deleted. The players' skins are kept, because they belong to your tenant.
