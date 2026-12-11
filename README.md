# EasySystems

> Überblick über alle EasySystems-Plugins.

![Paper](https://img.shields.io/badge/Paper-26.3-blue) ![Java](https://img.shields.io/badge/Java-25-orange)

EasySystems ist eine Familie kleiner, einheitlicher Paper-Plugins für einen SMP unter Freunden. Jedes Plugin lebt in einem eigenen Repository, wird einzeln gebaut und sieht in Chat, Menüs und Sounds aus wie aus einem Guss.

## Plugins

| Plugin | Beschreibung | Hauptbefehle | Abhängigkeiten |
|--------|--------------|--------------|----------------|
| [EasyBans](https://github.com/GGIvcx/EasyBans) | Leichtgewichtiges Ban-Plugin mit Menü | `/ban` | keine |
| [EasyDeathCount](https://github.com/GGIvcx/EasyDeathCount) | Todeszähler in der Tablist | keine | keine |
| [EasyHelp](https://github.com/GGIvcx/EasyHelp) | Frei konfigurierbare Hilfe-Seite für `/help` | `/help` | keine |
| [EasyLogs](https://github.com/GGIvcx/EasyLogs) | Chat, Befehle und Beitritte in Tagesdateien, durchsuchbar im Spiel | `/logs` | keine |
| [EasyMaintenance](https://github.com/GGIvcx/EasyMaintenance) | Einfacher Wartungsmodus für den Server | `/maintenance` | keine |
| [EasyStats](https://github.com/GGIvcx/EasyStats) | Spielerstatistiken und Bestenlisten | `/stats` | keine |
| [EasyTeams](https://github.com/GGIvcx/EasyTeams) | Teamverwaltung per Menü auf Basis von LuckPerms | `/team`, `/tc` | LuckPerms |
| [EasyTweaks](https://github.com/GGIvcx/EasyTweaks) | Sammlung kleiner Tweaks, die einzeln zu klein für ein eigenes Plugin wären | `/easytweaks` | keine |
| [EasyVanish](https://github.com/GGIvcx/EasyVanish) | Unsichtbar sein, ohne Spuren zu hinterlassen | `/v`, `/vlist`, `/vsettings` | LuckPerms (optional, für den Suffix-Modus) |

Details zu Features, Befehlen und Konfiguration stehen in der README des jeweiligen Plugins.

## Gemeinsame Konventionen

- Permissions folgen dem Schema `easysystems.<plugin>.<action>`.
- Admin-Befehle von EasyBans, EasyLogs, EasyMaintenance, EasyStats, EasyTweaks und EasyVanish sind für Spieler ohne Berechtigung unsichtbar; sie bekommen die Meldung "unbekannter Befehl".
- Alle Texte im Spiel und in der Konsole sind standardmäßig auf Englisch; die READMEs sind auf Deutsch, die Modrinth-Beschreibungen (`MODRINTH.md`) auf Englisch.
- Texte nutzen MiniMessage statt Legacy-Farbcodes (Ausnahme: EasyHelp liest in der Config zusätzlich `&`-Codes).
- Einheitlicher Chat-Prefix `PluginName ┃` (Prefix in Gold, Text grau, Werte gelb, Erfolg grün, Fehler rot).
- Einheitliche Sounds für Erfolg, Fehler und Klicks in Menüs.
- Einheitlicher GUI-Stil: dunkelgrauer Titel, graue Glas-Füllung, Navigation (Previous page / Next page, Back, Close) an festen Slots.

## Installation

1. Die gewünschten Plugin-Jars in den Ordner `plugins/` des Servers legen.
2. [LuckPerms](https://luckperms.net/) installieren, falls EasyTeams verwendet wird (für EasyVanish optional, für den optionalen LuckPerms-Suffix-Modus).
3. Server neu starten.

## Build

Jedes Plugin wird einzeln in seinem eigenen Ordner gebaut (Maven, JDK 25):

```bash
JAVA_HOME=<JDK 25> mvn clean package
```

Alle Plugins nacheinander bauen (Repos vorher nebeneinander klonen):

```bash
export JAVA_HOME=<JDK 25>
for p in EasyBans EasyDeathCount EasyHelp EasyLogs EasyMaintenance EasyStats EasyTeams EasyTweaks EasyVanish; do
  (cd "$p" && mvn clean package) || failed="$failed $p"
done
[ -z "$failed" ] || echo "Fehlgeschlagen:$failed"
```

Schlägt ein Build fehl, laufen die übrigen weiter; am Ende werden die fehlgeschlagenen Plugins aufgelistet.

Die fertigen Jars liegen jeweils unter `<Plugin>/target/`.
