# Getting Started

1. **Get a licence.** Choose a plan on [skin-creator.com](https://skin-creator.com), or start the free 14-day trial. After the purchase you get an e-mail to set up your [Dashboard](https://dashboard.skin-creator.com) account.
2. **Create a tenant** in the Dashboard. A tenant is your organization: your licences, servers and team belong to it.
3. **Activate your licence** under *Licences*.
4. **Create a server** under *Servers*. Give it a name and select the licence. The Dashboard then shows a setup command with a one-time **setup code**.
5. **Install the plugin.** Download the [newest version](https://cdn.skin-creator.com/plugin/skincreator.jar) (1.5.4 or newer), put the `.jar` into the `plugins` folder of your server and start the server.
6. **Connect the plugin.** Run the setup command in the server console, e.g. `sc applyconfig <code>` (in game as an operator: `/sc applyconfig <code>`). The plugin saves `Server_Id`, `Licence_Id` and `Server_Secret` in its config and connects right away, no restart needed. The Dashboard shows *Connected*.
   A setup code works once and for 30 minutes. For a new one, open your server's page → *Plugin & setup* → *Create setup code*. If you prefer to enter the values by hand, see [Configuration](Configuration).
7. **Try it in game:** `/skincreator edit`.

Optional next steps:
- Choose the skin packs and the skin limit per player: [Server Settings](Server-Settings)
- Upload your own skin parts: [Custom Skin Packs](Custom-Skin-Packs)
- Set a default skin for all players: [Default Skin](Default-Skin)
- Add your own MineSkin API key so saving skins is faster: [Team and Account](Team-and-Account#mineskin-api-key)

## Networks (BungeeCord, Velocity)

Install the plugin on every backend server, not on the proxy, and create a server in the Dashboard for each of them (steps 4 to 8). Each server uses one server slot of your plan. If SkinsRestorer is installed on the proxy, remove it there so it doesn't overwrite the skins when players switch servers.
