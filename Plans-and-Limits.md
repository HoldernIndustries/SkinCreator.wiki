# Plans and Limits

Prices and the current plans are on [skin-creator.com](https://skin-creator.com). Every plan runs for one month and renews automatically until you cancel it. The trial runs for 14 days and can be used once.

| Plan | Servers | Players online at the same time | Server IPs | Skins (all players together) |
|---|---|---|---|---|
| Trial | 1 | 10 | 1 | 50 |
| Basic | 1 | 50 | 1 | 1,000 |
| Pro | 5 | 200 | 2 | 3,000 |
| Premium | 10 | 1,000 | 3 | 10,000 |
| Enterprise | 100 | 10,000 | 10 | 100,000 |

- **Servers:** Minecraft servers with the plugin connected at the same time. In a network, every backend server counts.
- **Players:** Players online at the same time. Any number of players can own skins.
- **Server IPs:** Different IP addresses your servers connect from. You can change the IP at any time.
- **Skins:** All skins of all players of your tenant together. How many skins a single player may create is set per server, see [Server Settings](Server-Settings#skin-settings).

## When you reach a limit

Owners and admins get an e-mail when a limit is nearly reached (at most once every 30 days per limit). Most paid plans have a small buffer above the listed numbers. When the buffer is used up:
- more servers, IPs or players: further servers can't connect
- skins: players can't create new skins

## Licences

Licences are listed under *Licences* in the [Dashboard](https://dashboard.skin-creator.com), with their status (*Active*, *Expiring soon*, *Expired*). Each server uses one licence; select it in the [server settings](Server-Settings).

To upgrade, buy the bigger plan. The Dashboard then has a licence for the new plan; select it in your servers' settings and enter the new `Licence_Id` in the [config.yml](Configuration).

When a licence expires, the plugin stops working on its servers and players see their normal Minecraft skin. Their skins are kept until the [player data retention](Team-and-Account#tenant-settings) deletes them.

To cancel, use [Cancel contract](https://skin-creator.com/kuendigen) or write to [info@skin-creator.com](mailto:info@skin-creator.com).
