<p align="center">
    <img width="550" src="https://raw.githubusercontent.com/axtonprice/axtons-emotes/refs/heads/main/.github/media/banner.png" alt="Axton's Emotes">
</p>

<p align="center">
    <a href="https://github.com/axtonprice/axtons-emotes/releases">
        <img src="https://img.shields.io/github/release/axtonprice/axtons-emotes?include_prereleases=&sort=semver&color=blue&label=latest&logo=GitHub" alt="Latest Release">
    </a>
    <a href="https://app.codacy.com/gh/axtonprice/axtons-emotes/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade">
        <img src="https://app.codacy.com/project/badge/Grade/09d0abf7deae4a0ea1c5b871eab45464" alt="Codacy Grade">
    </a>
    <a href="https://modrinth.com/plugin/axtonsemotes">
        <img src="https://img.shields.io/modrinth/dt/axtonsemotes?logo=Modrinth&label=Modrinth" alt="Modrinth Downloads">
    </a>
    <a href="https://www.curseforge.com/minecraft/bukkit-plugins/axtons-emotes">
        <img src="https://img.shields.io/curseforge/dt/1086817?logo=CurseForge&label=CurseForge" alt="CurseForge Downloads">
    </a>
    <a href="https://www.spigotmc.org/resources/axtons-emotes.119499/">
        <img src="https://img.shields.io/spiget/downloads/119499?logo=SpigotMC&label=Spigot" alt="Spigot Version">
    </a>
    <a href="https://discord.gg/dP3MuBATGc">
        <img src="https://img.shields.io/discord/308323056592486420?logo=discord&logoColor=white" alt="Discord Chat">
    </a>
</p>

## Commands

Below is a list of all plugin commands, along with their corresponding permission nodes.

| Command             | Description                                                                                | Permission Node                     | Default Access     |
| ------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------| ------------------ |
| `/emote`, `/e`      | Execute an emote command.                                                                  | `axtonsemotes.emotes.use`           | Granted by default |
| `/emotes`           | List all emotes available to the player.                                                   | `axtonsemotes.emotes.list`          | Granted by default |
| `/toggleemotes`     | Toggle shared emotes for yourself, preventing others from performing shared emotes on you. | `axtonsemotes.emotes.selftoggle`    | Granted by default |
| `/ae reload`        | Reload the plugin configuration.                                                           | `axtonsemotes.admin.reload`         | Operator           |
| `/ae version`       | Check the plugin's current version and latest release.                                     | `axtonsemotes.admin.version`        | Operator           |
| `/ae toggledebug`   | Toggle debug mode to show detailed plugin execution logs.                                  | `axtonsemotes.admin.toggledebug`    | Operator           |
| `/ae togglemetrics` | Enable or disable BStats anonymous metrics tracking.                                       | `axtonsemotes.admin.togglemetrics`  | Operator           |
| `/ae resetlang`     | Reset language files to the plugin defaults.                                               | `axtonsemotes.admin.resetlang`      | Operator           |
| `/ae resetemotes`   | Resets emote.yml configuration to the plugin defaults.                                     | `axtonsemotes.admin.resetemotes`    | Operator           |
| `/ae help`          | Provides a link to the plugin documentation.                                               | `axtonsemotes.admin.help`           | Operator           |
|                     | Notify administrators of plugin updates when they join the server.                         | `axtonsemotes.admin.updatenotify`   | Operator           |
|                     | Allows players to use `/emotes` even if disabled in the config.                            | `axtonsemotes.admin.list-override`  | Operator           |
|                     | Allows players to bypass the minimum block distance configured for shared emotes.          | `axtonsemotes.admin.bypassradius`   | Operator           |
|                     | Allows players to bypass the configured cooldown time for emote executions.                | `axtonsemotes.admin.bypasscooldown` | Operator           |

> **Note:** Commands marked as *Operator* require the user to have the corresponding permission node, or be a server operator (`op`). Commands marked as *Granted by default* are available to all players.

---

## Permissions

Below is the full list of permission nodes as defined in `plugin.yml`:

```yml
permissions:
  axtonsemotes.emotes.use:
    default: true
  axtonsemotes.emotes.list:
    default: true
  axtonsemotes.emotes.selftoggle:
    default: true
  axtonsemotes.admin.bypassradius:
    default: op
  axtonsemotes.admin.bypasscooldown:
    default: op
  axtonsemotes.admin.list-override:
    default: op
  axtonsemotes.admin.version:
    default: op
  axtonsemotes.admin.reload:
    default: op
  axtonsemotes.admin.updatenotify:
    default: op
  axtonsemotes.admin.toggledebug:
    default: op
  axtonsemotes.admin.togglemetrics:
    default: op
  axtonsemotes.admin.resetlang:
    default: op
  axtonsemotes.admin.resetemotes:
    default: op
  axtonsemotes.admin.help:
    default: op
```
