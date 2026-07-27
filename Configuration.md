# config.yml
The config.yml allows you to customize the [SkinCreator](https://github.com/HoldernIndustries/SkinCreator).

The config.yml looks like:
```
# The language of the plugin. The according file 'messages_<language code>.yml' will get loaded.
# Supported languages by default: en, de
# To add another language, create a file called 'messages_<your new language code>.yml' in the plugin folder and
# update the 'Language' setting to your new language code. Example: messages_es.yml
Language: 'en'

# Server ID from dashboard.skin-creator.com
Server_Id: 'YOUR_SERVER_ID_HERE'
# Licence ID from dashboard.skin-creator.com
Licence_Id: 'YOUR_LICENCE_ID_HERE'

# Whether anonymous usage statistics should be sent to bStats (https://bstats.org/plugin/bukkit/SkinCreator).
# This helps us understand how the plugin is used and improve it. No personal data is collected.
# Set to false to opt out.
Metrics: true
```

Other settings can be configured via the [SkinCreator Dashboard](https://dashboard.skin-creator.com).