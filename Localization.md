# Localization

## Plugin messages

The plugin messages are in `plugins/SkinCreator/locale/`. Included are `messages_en.yml` (English) and `messages_de.yml` (German). The language is set with `Language` in the [config.yml](Configuration).

**Change texts:** Edit the file of your language and restart the server. Your changes are kept when you update the plugin, and new messages are added automatically. If a message is missing in your file, the English text is used.

**Add a language:**
1. Copy `messages_en.yml` to `messages_<code>.yml`, e.g. `messages_es.yml`.
2. Translate the texts.
3. Set `Language: 'es'` in the `config.yml` and restart the server.

Color codes with `&` work, e.g. `&6` for gold. `%prefix%` inserts the `Prefix` message. With PlaceholderAPI installed, its placeholders work too.

The permission names are also set in the language file (`Permission_Command_...`), see [Permissions](Permissions).

## Skin editor

The skin editor is available in English and German. It uses the language of the player's Minecraft client. For all other languages it uses the server's *Default app language*, which you set in the Dashboard ([Server Settings](Server-Settings)).
