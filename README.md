# EasySystems

> Overview of all EasySystems plugins.

![Paper](https://img.shields.io/badge/Paper-26.3-blue) ![Java](https://img.shields.io/badge/Java-25-orange)

EasySystems is a family of small, consistent Paper plugins for an SMP among friends. Each plugin lives in its own repository, is built on its own, and looks like it was made in one piece across chat, menus and sounds.

## Plugins

| Plugin | Description | Main commands | Dependencies |
|--------|-------------|---------------|--------------|
| [EasyBans](https://github.com/GGIvcx/EasyBans) | Lightweight ban plugin with a menu | `/ban` | none |
| [EasyDeathCount](https://github.com/GGIvcx/EasyDeathCount) | Death counter in the tablist | none | none |
| [EasyHelp](https://github.com/GGIvcx/EasyHelp) | Freely configurable help page for `/help` | `/help` | none |
| [EasyLogs](https://github.com/GGIvcx/EasyLogs) | Chat, commands and joins written to daily files, searchable in-game | `/logs` | none |
| [EasyMaintenance](https://github.com/GGIvcx/EasyMaintenance) | Simple maintenance mode for the server | `/maintenance` | none |
| [EasyStats](https://github.com/GGIvcx/EasyStats) | Player statistics and leaderboards | `/stats` | none |
| [EasyTeams](https://github.com/GGIvcx/EasyTeams) | Team management via menu, based on LuckPerms | `/team`, `/tc` | LuckPerms |
| [EasyTweaks](https://github.com/GGIvcx/EasyTweaks) | Collection of small tweaks that would each be too small for a plugin of their own | `/easytweaks` | none |
| [EasyVanish](https://github.com/GGIvcx/EasyVanish) | Be invisible without leaving a trace | `/v`, `/vlist`, `/vsettings` | LuckPerms (optional, for the suffix mode) |

Details on features, commands and configuration are in the README of each plugin.

## Shared Conventions

- Permissions follow the scheme `easysystems.<plugin>.<action>`.
- Admin commands of EasyBans, EasyLogs, EasyMaintenance, EasyStats, EasyTweaks and EasyVanish are invisible to players without permission; they receive the message "unknown command".
- All in-game and console texts are in English by default, as are the READMEs and Modrinth descriptions.
- Texts use MiniMessage instead of legacy color codes (exception: EasyHelp additionally reads `&` codes in its config).
- Uniform chat prefix `PluginName ┃` (prefix in gold, text gray, values yellow, success green, errors red).
- Uniform sounds for success, errors and clicks in menus.
- Uniform GUI style: dark gray title, gray glass filler, navigation (Previous page / Next page, Back, Close) in fixed slots.

## Installation

1. Put the desired plugin jars into the server's `plugins/` folder.
2. Install [LuckPerms](https://luckperms.net/) if EasyTeams is used (optional for EasyVanish, for the optional LuckPerms suffix mode).
3. Restart the server.

## Build

Each plugin is built individually in its own folder (Maven, JDK 25):

```bash
JAVA_HOME=<JDK 25> mvn clean package
```

Build all plugins one after another (clone the repos next to each other beforehand):

```bash
export JAVA_HOME=<JDK 25>
for p in EasyBans EasyDeathCount EasyHelp EasyLogs EasyMaintenance EasyStats EasyTeams EasyTweaks EasyVanish; do
  (cd "$p" && mvn clean package) || failed="$failed $p"
done
[ -z "$failed" ] || echo "Failed:$failed"
```

If a build fails, the remaining ones continue; at the end the failed plugins are listed.

The finished jars are in `<Plugin>/target/`.
