# Platform Changelog

Changes to everything that runs on our side and is updated automatically: you don't have to install anything.

| Tag | Component |
|---|---|
| **Editor** | The skin editor your players open with `/skincreator edit` ([app.skin-creator.com](https://app.skin-creator.com)) |
| **Dashboard** | The admin dashboard ([dashboard.skin-creator.com](https://dashboard.skin-creator.com)) |
| **Service** | The SkinCreator service the plugin, editor and dashboard connect to |
| **Website** | [skin-creator.com](https://skin-creator.com), plans and checkout |

Changes to the Minecraft plugin are listed in the [Plugin Changelog](Changelog-Plugin).

---

## 2026-11-10
- **Dashboard**: Enabling two-factor authentication now also asks for your current password.
- **Dashboard**: Changing a server secret also invalidates open setup codes of that server.
- **Editor**: The editor shows the player name your own server reported for the player.
- **Website**: After a cancellation via the cancellation form, we check it and then send you the confirmation by e-mail. The page shown right after submitting still confirms the date and time of receipt.
- **Service**: Failed login attempts by others no longer lock you out when you sign in from a network you recently used.
- **Service**: Security improvements for accounts, e-mail confirmation, server connections and rate limits.

## 2026-11-09
- **Dashboard**: Limits for invitations: a tenant can send up to 10 invitations within 24 hours (accepted invitations don't count) and have up to 20 open invitations at the same time. The same e-mail address receives at most one invitation within 24 hours, also after a revoked invitation.
- **Dashboard**: A tenant can be renamed once within 24 hours. New tenant names can no longer contain dots; existing names stay as they are.
- **Service**: Security improvements for payments, server connections and dependencies.

## 2026-11-08
- **Dashboard**: Connect a server with one command: *Plugin & setup* → *Create setup code* shows `sc applyconfig <code>`. Run it in the server console and the plugin saves its configuration and connects right away, without copying IDs or the secret and without a restart (plugin 1.5.4 or newer). Right after creating a server, the code is created automatically. A code works once and for 30 minutes. It doesn't change the server secret, so it also works for servers whose secret can no longer be shown. Entering the values by hand is still possible under *Enter manually instead*.

## 2026-11-06
- **Website**: Purpur is listed as a supported server software, and Minecraft 1.12 and 1.12.1 as supported versions (tested on real servers).
- **Website**: The legal notice (Impressum) now states the VAT identification number.
- **Website**: After a purchase you land on a thank-you page that explains the next steps: check your inbox for the account email, sign in to the Dashboard and set up the plugin.
- **Website**: New FAQ entry: why players with a client-side skin mod (for example SkinShuffle) keep seeing their mod's skin while everyone else sees the SkinCreator skin.
- **Website**: Cleaner plan cards and example cases without emojis; the input fields of the VIP calculator are aligned on wide screens.
- **Dashboard**: Required fields are marked in all forms. Instead of a disabled button, saving shows which fields are missing and jumps to the first one.
- **Dashboard**: The plugin configuration from the setup can also be downloaded as a file, with a note to leave `Backend_Url` and `Frontend_Url` empty unless you host SkinCreator yourself.
- **Dashboard**: "Custom packs" offers a template to download, with example parts in the right format and a short guide.
- **Dashboard**: The licence pages explain that licences are purchased on skin-creator.com and only assigned to servers in the Dashboard.

## 2026-11-04
- **Service**: Free trial purchases are now processed reliably: right after checkout you receive your account email and the trial licence is set up. If you tried the trial earlier and received nothing, simply start it again or contact [info@skin-creator.com](mailto:info@skin-creator.com).
- **Website**: Download links to the plugin's [SpigotMC](https://www.spigotmc.org/resources/skincreator-custom-skins-from-a-web-editor-1-12-2-26-3.140227/) and [CurseForge](https://www.curseforge.com/minecraft/bukkit-plugins/skincreator) pages in the features section and the footer.
- **Website**: The start page now shows the SkinCreator trailer video.
- **Dashboard**: New "Activities" page: admins and owners see an audit log of all changes in their account — servers, licences, payments, members, packs and settings — with who did what and when, filterable by type.
- **Service**: All account changes are now recorded in an audit trail, including changes made by the system (for example payment processing).

## 2026-11-03
- **Website**: Links to the documentation and this changelog in the FAQ and the footer.
- **Website**: The website loads faster and is also available as a German start page at [skin-creator.com/de](https://skin-creator.com/de/).
- **Website**: New FAQ entries: why selling skins as a VIP perk complies with Mojang's usage guidelines, what happens when the SkinCreator service is unavailable, and which other plugins SkinCreator works with.

## 2026-11-02
- **Editor** (2.2.0 to 2.2.2): Uploading your own skin file in the browser no longer hangs after selecting the file.
- **Editor**: Asks before leaving a skin with unsaved changes.
- **Editor**: Tooltips on the editor tabs; the tab with the saved skins has a new list icon.
- **Editor**: The skin-creator.com badge in the bottom left corner is visible again; corrected German name of the light skin tones.
- **Service**: Switching skins in the wardrobe no longer fails in rare cases.
- **Website**: SkinsRestorer is no longer listed as a requirement (see plugin 1.5.0).

## 2026-10-30
- **Editor** (2.1.3): Skins with a missing texture show a fallback texture instead of failing to load.
- **Editor**: When saving, the editor checks that the name is not empty and not already used by another of your skins.
- **Editor**: Clearer error messages, also on mobile devices.

## 2026-10-27
- **Dashboard**: Step-by-step guide for creating your own MineSkin API key.
- **Service**: A MineSkin API key is checked when you save it, so an invalid key is noticed right away.
- **Dashboard**: Customers (tenants) can be renamed.
- **Website**: FAQ about proxy networks and the skin limit per player.

## 2026-10-26
- **Editor** (2.1.0 to 2.1.2): Respects the server setting for static skins: if your server doesn't allow uploading own skin files, the upload is hidden.
- **Editor**: Language preview, new calendar textures, and you return to the skin list after updating a skin.
- **Service**: Skin names are checked (not empty, at most 255 characters).
- **Website**: The setup steps mention the Server Secret.

## 2026-10-19
- **Service**: The company name from the checkout is used as the customer name, and e-mails are sent in the buyer's language.
- **Dashboard**: The customer name is pre-filled with the company name from the purchase.
- **Service**: Customer names may contain spaces and common special characters.

## 2026-10-09
- **Dashboard**: Plugin setup guide with the ready-to-copy `config.yml` values, live connection status and a setup checklist.
- **Service**: E-mail to owners and admins when a plan limit (players, skins, servers, IPs) is nearly reached, and 3 days before a trial ends.
- **Service**: More reliable skin signing with MineSkin (retries, identical skins are reused). Skins are no longer listed in the public MineSkin gallery.
- **Website**: Link previews for social media.

## 2026-10-08
- **Website**: Demo server `mc.skin-creator.com`: try SkinCreator without your own server.
- **Service**: Skins from the old standalone plugin can be imported on request.

## 2026-10-07
- **Service / Dashboard**: Player data retention: data of players who haven't been active for a set time (90 to 365 days, default 365) is deleted automatically. You set the period in the customer settings.
- **Service**: E-mails are sent in the language of your dashboard (German or English).

## 2026-10-06
- **Dashboard**: Custom skin packs: upload your own skin parts, set colors and permissions per part.
- **Dashboard**: Per server: a website link that the editor shows as a home button.
- **Service**: The editor shows which skin the player is currently wearing.

## 2026-10-05
- **Dashboard**: E-mail verification for new accounts, team roles (owner, admin, member), Server Secret per server.
- **Service**: Plan limits are checked reliably; expired licences and disabled servers are blocked.
- **Service**: Payments, refunds and cancellations from the checkout are processed automatically.
- **Website**: Revised legal texts, cancellation page ("Cancel contract"), cookie consent and contact form.

## 2026-07-29
- **Service**: Players can upload their own skin files (static skins).

## 2026-07-27
- **Launch of skin-creator.com:** Dashboard, skin editor 2.0 and the SkinCreator service go live together with [plugin 1.0.0](Changelog-Plugin#100-2026-07-27).

## 2026-07-15
- **Website**: skin-creator.com goes online.
