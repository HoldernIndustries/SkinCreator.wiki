# Plugin Changelog

All versions of the SkinCreator plugin that you install on your Minecraft server. The newest version is always available at
[cdn.skin-creator.com/plugin/skincreator.jar](https://cdn.skin-creator.com/plugin/skincreator.jar) and in the [Dashboard](https://dashboard.skin-creator.com). Older versions are listed at [cdn.skin-creator.com/plugin/versions](https://cdn.skin-creator.com/plugin/versions/).

We recommend always running the newest version. Changes to the Dashboard, the skin editor and the SkinCreator service are listed in the [Platform Changelog](Changelog-Platform).

| Version | Released | Minecraft / Java | SkinsRestorer | Download |
|---|---|---|---|---|
| **1.5.4** | 2026-11-06 | 1.12.2+, Java 8+ | optional | [skincreator-1.5.4.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.4.jar) |
| 1.5.3 | 2026-11-06 | 1.12.2+, Java 8+ | optional | [skincreator-1.5.3.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.3.jar) |
| 1.5.2 | 2026-11-03 | 1.12.2+, Java 8+ | optional | [skincreator-1.5.2.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.2.jar) |
| 1.5.1 | 2026-11-02 | 1.12.2+, Java 8+ | optional | [skincreator-1.5.1.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.1.jar) |
| 1.5.0 | 2026-11-02 | 1.12.2+, Java 8+ | optional | [skincreator-1.5.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.0.jar) |
| 1.4.0 | 2026-11-02 | 1.12.2+, Java 8+ | required | [skincreator-1.4.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.4.0.jar) |
| 1.3.3 | 2026-11-02 | Java 11+ | required | [skincreator-1.3.3.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.3.jar) |
| 1.3.2 | 2026-10-19 | Java 11+ | required | [skincreator-1.3.2.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.2.jar) |
| 1.3.1 | 2026-10-19 | Java 11+ | required | [skincreator-1.3.1.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.1.jar) |
| 1.3.0 | 2026-10-09 | Java 11+ | required | [skincreator-1.3.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.0.jar) |
| 1.2.1 | 2026-10-08 | Java 11+ | required | [skincreator-1.2.1.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.2.1.jar) |
| 1.2.0 | 2026-10-08 | Java 11+ | required | [skincreator-1.2.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.2.0.jar) |
| 1.1.0 | 2026-10-06 | Java 11+ | required | [skincreator-1.1.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.1.0.jar) |
| 1.0.1 | 2026-08-07 | Java 11+ | required | [skincreator-1.0.1.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.0.1.jar) (no longer connects) |
| 1.0.0 | 2026-07-27 | Java 11+ | required | [skincreator-1.0.0.jar](https://cdn.skin-creator.com/plugin/versions/skincreator-1.0.0.jar) (no longer connects) |

> [!IMPORTANT]
> Since version 1.1.0 every server authenticates with its own **Server Secret** from the Dashboard. Versions 1.0.0 and 1.0.1 don't send it and can no longer connect to the SkinCreator service. Please update to the newest version.

---

## 1.5.4 (2026-11-06)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.4.jar)

- **`/sc` works:** `/sc`, `/sc edit`, `/sc choose` and the other subcommands now work exactly like `/skincreator`.
- **Prepared: setup with one command.** `/sc applyconfig <code>` (in the console: `sc applyconfig <code>`) will connect a server with a one-time setup code from the Dashboard: no copying of IDs and secret, no restart. You can use it as soon as the Dashboard offers setup codes; until then, set up the server as before.
- New permission `skin.command.applyconfig` (default: operators).

## 1.5.3 (2026-11-06)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.3.jar)

- `/sc` as a short alias for `/skincreator`.

> [!WARNING]
> In 1.5.3 the `/sc` alias does not run any command. Fixed in 1.5.4.

## 1.5.2 (2026-11-03)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.2.jar)

- **Quieter log during short outages:** When the connection to the SkinCreator service drops for a moment (for example during an update of the service), the plugin reconnects on its own and only logs this as info. A warning appears only if there has been no connection for 2 minutes, then at most every 10 minutes. Once the connection is back, the log shows how long it was gone.
- **Update notice works again:** The plugin tells you in the server log when a new version is available.
- Gender-neutral wording in the messages shown when changing another player's skin (applies to new installations; existing message files are not changed).

## 1.5.1 (2026-11-02)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.1.jar)

- **Faster `/skincreator reset`:** The plugin remembers the player's own skin when they join, so a reset is applied instantly instead of waiting for the Mojang profile services. This also works behind BungeeCord and Velocity.
- On offline-mode servers and servers with SkinsRestorer, the player's own skin is loaded in the background on join and cached for a day (`plugins/SkinCreator/vanilla-skin-cache`).
- Shorter timeouts for the profile services. Names without a Mojang account are looked up less often.
- Players with offline UUIDs now also get the premium skin of their name behind a proxy in offline mode.

## 1.5.0 (2026-11-02)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.5.0.jar)

- **SkinsRestorer is now optional.** SkinCreator applies skins itself on Paper, Spigot and Bukkit. If SkinsRestorer is installed, SkinCreator keeps using it. The server log shows which way is used ("Applying skins with ...").
- On Spigot and Bukkit, players see their own new skin right away (the player is refreshed without leaving the world).
- Offline-mode servers without SkinsRestorer get the premium skin of the player's name from Mojang.
- More reliable skin lookups: if one profile service gives no usable answer, the next one is tried.
- A skin is no longer applied twice in a row after saving it in the editor.

## 1.4.0 (2026-11-02)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.4.0.jar)

- **Support for Minecraft 1.12.2 and newer on Java 8 and newer** (before: Java 11).
- The skin heads in the wardrobe (`/skincreator choose`) now also show the skin on Spigot and Bukkit, not only on Paper.
- Tested with Minecraft 26.1.2, 26.2 and 26.3.

## 1.3.3 (2026-11-02)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.3.jar)

- Fix for other plugins that read a player's skin from SkinCreator (`SkinService#getSkin(UUID)`). In 1.3.2 this method was missing from the jar.

## 1.3.2 (2026-10-19)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.2.jar)

- `/skincreator default` now tells the player when no default skin is configured, or when their own skin takes precedence and they have to run `/skincreator reset` first.
- New messages: `Default_Skin_Not_Configured`, `Default_Skin_Custom_Skin_Selected`, `Skin_Default_Other_Custom_Skin_Selected`. Missing keys in your own language files fall back to the built-in texts.

## 1.3.1 (2026-10-19)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.1.jar)

- **Permissions are declared in the `plugin.yml`.** Without a permission plugin, all players can now use the commands for themselves; the `.other` permissions stay with operators. See [Permissions](Permissions).
- New permission `skin.command.player` (all commands for yourself) and `skin.command.*` (everything, also for other players).

## 1.3.0 (2026-10-09)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.3.0.jar)

- **Skins survive service outages:** The last applied skin of every player is stored locally (`plugins/SkinCreator/skin-cache`). If the SkinCreator service can't be reached when a player joins, they still get their skin. Entries older than 90 days are removed.
- Faster reconnect to the SkinCreator service after a connection loss.

## 1.2.1 (2026-10-08)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.2.1.jar)

- No changes to the plugin itself.

## 1.2.0 (2026-10-08)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.2.0.jar)

- **Item models for the menus:** New file `custom_model.yml`. You can show item models from your own resource pack in the wardrobe. Without entries, the normal Minecraft items are used and no resource pack is needed. See [Configuration](Configuration#custom_modelyml).

## 1.1.0 (2026-10-06)
[Download](https://cdn.skin-creator.com/plugin/versions/skincreator-1.1.0.jar)

> [!IMPORTANT]
> Requires the new `Server_Secret` in the `config.yml`. Create it in the Dashboard on your server's page.

- **New required setting `Server_Secret`:** Each server authenticates with its own secret.
- New settings `Backend_Url` and `Frontend_Url` (leave them empty) and `Debug_Logging` for troubleshooting. See [Configuration](Configuration).
- **More stable connection:** Heartbeat every minute, automatic re-registration after connection problems instead of disabling the plugin.
- `Server_Id` and `Licence_Id` are checked on startup, with a clear error message.
- Selecting a skin in the wardrobe is now saved, so the player keeps it on other servers and after a rejoin.
- A deleted skin that was in use is replaced by the default skin or the player's own skin.
- Commands and menus no longer block the server's main thread; the wardrobe menu can no longer be used to take items.
- The help (`/skincreator`) only shows the commands the player has permission for. The `Help` list in the language files was replaced by one key per line (`Help_Header`, `Help_Edit`, ...). If you had changed the old list, please move your texts to the new keys.
- Tab completion only suggests player names to players with the `.other` permission.
- New messages `Backend_Unavailable` and `Normal_Skin_After_Rejoin`.

## 1.0.1 (2026-08-07)

- **Server default skin:** Players without their own skin get the default skin configured in the Dashboard.
- New command `/skincreator default` to receive the default skin again after a reset.

## 1.0.0 (2026-07-27)

- First version for the skin-creator.com service: skins are created in the web editor at app.skin-creator.com and stored centrally, so players have them on all your servers.
- Commands `/skincreator edit`, `/skincreator choose` and `/skincreator reset`.

## Before 1.0.0

Before the skin-creator.com service, SkinCreator was a standalone plugin with its own web server and asset packs on the Minecraft server. These versions are no longer supported. If you used the standalone plugin, [contact us](mailto:info@skin-creator.com): we can import your players' skins.
