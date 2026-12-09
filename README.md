# KillStats

A Minecraft Fabric mod that tracks your entity kills during gameplay sessions and displays live statistics via a configurable in-game HUD overlay.

## Features

- Per-mob kill tracking with live HUD display
- Estimated drop values in Emeralds (with Looting support)
- Full and compact HUD display modes
- Configurable HUD position, opacity, and scale
- Session timer with start/pause/resume controls
- Auto-pause timer when opening menus
- Milestone notifications for total and per-mob kills
- Boss kill flash effects and sound alerts
- Session summary in chat on world exit or reset
- Optional persistent sessions across world exits
- Client-side only - no server required

## Compatibility

There is a separate download for every Minecraft version – pick the file that matches your game version and mod loader.

| Minecraft | Fabric | NeoForge | Java |
|---|:---:|:---:|:---:|
| 26.4 | ✅ | — | 25+ |
| 26.3 | ✅ | — | 25+ |
| 26.2 | ✅ | — | 25+ |
| 26.1 – 26.1.2 | ✅ | — | 25+ |

- **Fabric API** – required on Fabric
- **YACL** (YetAnotherConfigLib) – optional, adds the in-game config screen
- **Mod Menu** – optional, Fabric only: opens the config screen from the mod list
- **Server** – client-side only, not needed on the server

## Download

Download the latest release from [Modrinth](https://modrinth.com/mod/killstats) or [GitHub Releases](https://github.com/DennisTheGamer/KillStats/releases).

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/)
2. Download [Fabric API](https://modrinth.com/mod/fabric-api)
3. Download KillStats (this mod)
4. Place both JAR files in your `mods` folder
5. Launch Minecraft

## Configuration

Open the config screen via ModMenu. Settings are organized in three tabs:

- **HUD Settings** - Position, always visible, opacity, scale
- **Session Settings** - Summary, timer pause in menu, persistent sessions
- **Milestones** - Sound alerts, milestone interval

Keybinds are listed under **Controls > KillStats**:
- `K` - Start/Pause/Resume timer
- `L` - Reset session
- `J` - Toggle compact mode

Config file is saved at `config/killstats.json5`.

## Building from Source

```bash
git clone https://github.com/DennisTheGamer/KillStats.git
cd KillStats
./gradlew build
```

The compiled JAR will be in `build/libs/`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Credits

- **Author**: Dennis_thegamer
- **Built with**: Fabric, Fabric API, YACL

## Support

- Report bugs on [GitHub Issues](https://github.com/DennisTheGamer/KillStats/issues)
- Visit the [Modrinth page](https://modrinth.com/mod/killstats) for more information
