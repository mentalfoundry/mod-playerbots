<p align="center">
    <a href="https://github.com/mod-playerbots/mod-playerbots/blob/master/README.md">English</a>
    |
    <a href="https://github.com/mod-playerbots/mod-playerbots/blob/master/README_CN.md">中文</a>
    |
    <a href="https://github.com/mod-playerbots/mod-playerbots/blob/master/README_ES.md">Español</a>
</p>


<div align="center">
  <img src="banner.png" alt="Playerbots Banner" width="700px">
</div>

<div align="center">
    <img src="https://github.com/mod-playerbots/mod-playerbots/actions/workflows/macos_build.yml/badge.svg">
    <img src="https://github.com/mod-playerbots/mod-playerbots/actions/workflows/core_build.yml/badge.svg">
    <img src="https://github.com/mod-playerbots/mod-playerbots/actions/workflows/windows_build.yml/badge.svg">
</div>

# Playerbots Module
`mod-playerbots` is an [AzerothCore](https://www.azerothcore.org/) module that adds player-like bots to a server. The project is based off [IKE3's Playerbots](https://github.com/ike3/mangosbot).

Features include:

- The ability to log in alt characters as bots, allowing players to interact with their other characters, form parties, level up, and more
- Random bots that wander through the world, complete quests, and otherwise behave like players, simulating the MMO experience
- Bots capable of running most raids and battlegrounds
- Highly configurable settings to define how bots behave
- Excellent performance, even when running thousands of bots

We also have a **[Discord server](https://discord.gg/NQm5QShwf9)** where you can discuss the project, ask questions, and get involved in the community!

## About this fork (DazerothCore)

This is a fork of [mod-playerbots/mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) for a small private server. The `master` branch mirrors upstream. The `dazerothcore` branch holds the changes below. Upstream updates are merged into it, not rebased. The changes do not need any core changes: the `dazerothcore` branch builds with the normal [Playerbot core branch](https://github.com/mod-playerbots/azerothcore-wotlk/tree/Playerbot).

### Guild bots only with a real guildmate online

A new option for small servers. When several people play, the random bots in one player's guild keep levelling and questing while a different player is online. They then race ahead of their guild. With this option on, random bots in a guild led by a real player stay offline until a real member of that guild logs in:

- They log in `GuildBotsLoginDelay` seconds (30 by default) after a real guildmate logs in. They are added on top of the normal random bot count, and other bots are trimmed back to make room.
- They log out `GuildBotsLogoutDelay` seconds (300 by default) after the last real guildmate logs out.
- A bot that is in a group with a real player does not log out.

The option is off by default. To turn it on, set this in `playerbots.conf`:

```ini
Playerbots.GuildBotsOnlyWithRealGuildmates = 1
Playerbots.GuildBotsLoginDelay = 30
Playerbots.GuildBotsLogoutDelay = 300
```

It works well with `Playerbots.DisabledWithoutRealPlayer = 1`, which keeps all random bots offline while no real player is online.

### Busier capital cities while a real player is there

Without this option, random bots go to a capital city only now and then, and leave again after a few minutes. A capital city usually holds only one or two bots. With this option on, idle random bots are brought into a capital city while a real player is in it:

- The bots arrive at city NPCs such as the bank, auction house, inn, flight master, trainers and vendors. Each arrival spot is at least 60 yards from every real player, so you do not see bots appear.
- Only bots of the city's faction arrive. Shattrath and Dalaran take bots of both factions, and only bots of level 58+ and 68+.
- Bots below `CityPopulateMinLevel`, grouped bots, bots in combat, and bots in a zone with a real player are not used. Your friends' levelling zones are not emptied.
- In the city the bots only wander, visit NPCs and rest. They do not leave for quests, grinding or flights.
- `CityPopulateStayTime` seconds after the last real player leaves the city, the bots go back to their normal activities. Most leave on their own. The others are teleported away 5 to 20 minutes later.

The option is off by default. To turn it on, set this in `playerbots.conf`:

```ini
Playerbots.CityPopulateWithRealPlayer = 1
Playerbots.CityPopulateTarget = 25            # bots in the city
Playerbots.CityPopulateMinLevel = 10
Playerbots.CityPopulateArrivalsPerCheck = 4   # bots that arrive at each randombot update (RandomBotUpdateInterval)
Playerbots.CityPopulateStayTime = 300         # seconds after the last real player left
```

The bots come from the existing random bot population, so no more bots log in. With the default `RandomBotUpdateInterval` of 20 seconds, a city is full after about two minutes.

### Pick a race with `addclass`

`addclass` adds a bot of a given class from the addclass account pool. On this branch it also takes an optional race. The race and gender can be in any order:

```
.playerbot bot addclass <class> [race] [male|female]
```

| Option | Values |
|---|---|
| Class | `warrior`, `paladin`, `hunter`, `rogue`, `priest`, `dk`, `shaman`, `mage`, `warlock`, `druid` |
| Race | `human`, `dwarf`, `nightelf` (`ne`), `gnome`, `draenei`, `orc`, `undead` (`forsaken`), `tauren`, `troll`, `bloodelf` (`be`) |
| Gender | `male` (`0`), `female` (`1`) |

Class names must be in lower case. Race and gender names can be in any case. A `dk` needs the master to be at least the Death Knight start level (`StartHeroicPlayerLevel` in `worldserver.conf`, 55 by default).

Examples:

```
.playerbot bot addclass mage gnome female
.playerbot bot addclass female paladin draenei
.playerbot bot addclass hunter
```

The command shows an error if the race cannot be that class (for example, a Gnome druid) or belongs to the other faction. The pool holds a fixed set of characters, so a valid race and class can still have no character free. In that case the command lists the races that have a free character of that class, for example: `No Troll rogue is available. Available races: Blood Elf, Orc, Undead.`

Race and gender come from the server's character cache, so the command no longer runs a database query for each candidate character.

## Installation

Supported platforms are Ubuntu, Windows, and macOS. Other Linux distributions may work, but may not receive support.

> **Important:** All `mod-playerbots` installations require a custom fork of AzerothCore: [mod-playerbots/azerothcore-wotlk (Playerbot branch)](https://github.com/mod-playerbots/azerothcore-wotlk/tree/Playerbot). The standard AzerothCore repository will **not** work.

### Quick Start

```bash
git clone https://github.com/mod-playerbots/azerothcore-wotlk.git --branch=Playerbot
cd azerothcore-wotlk/modules
git clone https://github.com/mod-playerbots/mod-playerbots.git --branch=master
```

Then build the server following the platform-specific instructions in our **[Installation Guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)**.

> **Testing branch:** A `test-staging` branch is available with the latest features and fixes before they are merged into `master`. To use it, clone with `--branch=test-staging` instead. Note that this branch may contain unstable or breaking changes — use it at your own risk and only if you are comfortable troubleshooting issues.

### Detailed Guides

| Guide | Description |
|---|---|
| **[Installation Guide](https://github.com/mod-playerbots/mod-playerbots/wiki/Installation-Guide)** | Full step-by-step instructions for clean installs, migrating from existing AzerothCore, Docker setup, adding modules, and updating |
| **[Troubleshooting](https://github.com/mod-playerbots/mod-playerbots/wiki/Troubleshooting)** | Solutions to the most common build errors, database issues, configuration mistakes, crashes, and platform-specific problems |

For additional references, see the [AzerothCore Installation Guide](https://www.azerothcore.org/wiki/installation) and [Installing a Module](https://www.azerothcore.org/wiki/installing-a-module) pages.

## Documentation

The [Playerbots Wiki](https://github.com/mod-playerbots/mod-playerbots/wiki) contains an extensive overview of AddOns, commands, raids with programmed bot strategies, and recommended performance configurations. Please note that documentation may be incomplete or out-of-date in some sections, and contributions are welcome.

Bots are controlled via chat commands. For larger bot groups, this can be cumbersome. Because of this, community members have developed client AddOns to allow controlling bots through the in-game UI. We recommend you check out their projects listed in the [AddOns and Submodules](https://github.com/mod-playerbots/mod-playerbots/wiki/Playerbot-Addons-and-Sub%E2%80%90Modules) page.

## Contributing

This project is still under development. We encourage anyone to make contributions, anything from pull requests to reporting issues. If you encounter any errors or experience crashes, we encourage you [report them as GitHub issues](https://github.com/mod-playerbots/mod-playerbots/issues/new?template=bug_report.md). Your valuable feedback will help us improve this project collaboratively.

If you make coding contributions, `mod-playerbots` complies with the [C++ Code Standards](https://www.azerothcore.org/wiki/cpp-code-standards) established by AzerothCore. Each Pull Request must include all test scenarios the author performed, along with their results, to demonstrate that the changes were properly verified.

We recommend joining the [Discord server](https://discord.gg/NQm5QShwf9) to make your contributions to the project easier, as a lot of active support is carried out through this server.

Please click on the "⭐" button to stay up to date and help us gain more visibility on GitHub!

## Acknowledgements

`mod-playerbots` is based on [ZhengPeiRu21/mod-playerbots](https://github.com/ZhengPeiRu21/mod-playerbots) and [celguar/mangosbot-bots](https://github.com/celguar/mangosbot-bots). We extend our gratitude to [@ZhengPeiRu21](https://github.com/ZhengPeiRu21) and [@celguar](https://github.com/celguar) for their continued efforts in maintaining the module.

Also, a thank you to the many contributors who've helped build this project:

<a href="https://github.com/mod-playerbots/mod-playerbots/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=mod-playerbots/mod-playerbots" />
</a>
