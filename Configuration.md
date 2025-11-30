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
        <img alt="Spigot Version" src="https://img.shields.io/spiget/downloads/119499?logo=SpigotMC&label=Spigot">
    </a>
    <a href="https://discord.gg/dP3MuBATGc">
        <img src="https://img.shields.io/discord/308323056592486420?logo=discord&logoColor=white" alt="Discord Chat">
    </a>
</p>

## Example Emotes

Below are examples of correctly structured emote commands for your plugin.

### Expression Emote Example

An **expression emote** is displayed only to the player and optionally to nearby players, without requiring interaction with another player:

```yml
commands:
  cry:
    enabled: true
    type: "expression"
    messages:
      player: "&7You cry yourself in sorrow..."
      target: "&7&l%player%&r&7 cries in a corner..."
    effects:
      particle: "NONE"
      sound: "ENTITY_CAT_HURT"
```

**Explanation:**

* `enabled`: `true` or `false` – whether the emote is active.
* `type`: `"expression"` for solo emotes.
* `messages.player`: Message shown to the player executing the emote.
* `messages.target`: Message shown to targeted player.
* `effects.particle`: Particle effect to play (use a valid `Particle` enum).
* `effects.sound`: Sound effect to play (use a valid `Sound` enum).

---

### Shared Emote Example

A **shared emote** is performed between two players:

```yml
  hug:
    enabled: true
    type: "shared"
    messages:
      player: "&cYou hugged &l%target%&r&c!"
      target: "&c&l%player%&r&c hugged you!"
    effects:
      particle: "HEART"
      sound: "ENTITY_CAT_PURR"
```

**Explanation:**

* `type`: `"shared"` – requires a target player to interact with.
* `%player%` and `%target%` placeholders are automatically replaced with player names.
* `effects` work the same as in expression emotes.

---

## Sound & Particle Effects

Both `particle` and `sound` fields must correspond to valid **enum constants** in Spigot:

* **Particle examples:** `CAMPFIRE_SIGNAL_SMOKE`, `COPPER_FIRE_FLAME`, `HEART`, `NONE`
* **Sound examples:** `BLOCK_ANCIENT_DEBRIS_FALL`, `BLOCK_ANVIL_BREAK`, `ENTITY_CAT_PURR`, `ENTITY_CAT_HURT`

> **Important:** Availability depends on your Minecraft server version. Some enums may not exist in older versions (and vice versa). 

> Some particle/sounds may also require additional parameters, which is not currently supported by AxtonsEmotes.

* [Particle effects (SpigotMC Javadocs)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html#enum-constant-summary)
* [Sound effects (SpigotMC Javadocs)](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html#enum-constant-summary)
