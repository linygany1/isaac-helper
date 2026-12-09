# Isaac Helper

**English** | [Русский](README.ru.md)

This is an early version. The route tracker and the overlay are solid. The auto-dodge is an experiment: it is **not perfect**.
It needs a lot of manual testing and fixing on real runs. If it fails you somewhere, send me the clip (see
[Reporting auto-dodge mistakes](#reporting-auto-dodge-mistakes)) and I will try to fix it.
**Use the auto-dodge at your own discretion.**

Three helpers for The Binding of Isaac: Repentance / Repentance+ (Steam, Windows):

1. **100% route tracker**: a page in your browser that shows which step of the 100% / Dead God route to do now and
   what is left for each character. It reads your save file and never touches the game.
2. **Overlay** (the Isaac Helper Overlay mod): secret room entrances, tinted rocks, the crawlspace under a rock,
   and a summary of the floor.
3. **Dodge helper** (the Isaac Dodge Bridge mod plus the `dodge_server.py` program): shows where projectiles will fly
   and where to step. It can also move your character out of the way by itself (auto-dodge).

Every part can be switched off in `настройки.ini` (the settings file).

## How much to trust it

| Feature | Reliability |
|---|---|
| **Route tracker** | Works: achievements come straight from your save. The route itself is [Neonomi's Dead God route guide](https://docs.google.com/spreadsheets/d/1JIS6TO0zUq8P7eR6KB5GSSu8oUckTOLflxubcwtv_D4) (Google Sheets) |
| **Overlay** (secret rooms, tinted rocks, floor summary) | Works: the data comes from the game itself |
| **Dodge hints** (projectile paths, "step here", time to hit) | A good hint, but a prediction: bosses with new attacks can fool it. It learns attacks while you play |
| **Auto-dodge** | **Experimental, not perfect.** It can steer you into a hit, a corner or a worse spot. Needs manual tests and fixes. Use it at your own discretion; hold Left Alt or press F7 to take control back |

## Requirements

* Windows 10 or 11.
* The Binding of Isaac: Rebirth with Repentance or Repentance+ on Steam.
* Python 3.8 or newer from [python.org](https://www.python.org/downloads/). Tick "Add python.exe to PATH" when installing.

## Install

1. Download `IsaacHelper_<version>.zip` from [Releases](https://github.com/linygany1/isaac-helper/releases/latest).
2. Unpack it into any folder (not inside the game folder).
3. Run `Установить.bat` (Install) once. It:
   * finds the game through Steam (any drive, any Steam library);
   * copies the two mods into the game's `mods` folder;
   * installs the `numpy` library for the dodge helper;
   * builds the enemy animation data (`dodge\anim_db.json`) from the game files on your PC (about a minute).
     No game files are shipped in the archive.

If the game is not found, put its folder (the one with `isaac-ng.exe`) into `настройки.ini`, line `path =` under `[game]`,
and run `Установить.bat` again.

## Run

Start the game with `Играть.bat` (Play) instead of Steam. It updates the mods, opens the tracker page, starts Isaac and
runs the dodge program in the same window. Keep that window open while you play.

The dodge helper needs the game to be started with `--luadebug`, otherwise the mod cannot talk to the program.
`Играть.bat` does that for you. **Note:** with `--luadebug` every enabled mod can access files and the network, so keep
only mods you trust enabled. If the dodge helper is off in the settings, the game starts without `--luadebug`.

The tracker on its own, without the game: `Открыть трекер.bat` (Open tracker).

## Updates

`Играть.bat` checks GitHub for a newer version on every start and installs it by itself before launching the game.
Nothing needs to be reinstalled. Your `настройки.ini`, clips and everything the dodge helper has learned
(`dodge\*.json`) are kept; the mods in the game folder are updated on the next start. The updater only contacts GitHub
and sends nothing about you.

* Turn it off: `[update] auto = no` in `настройки.ini`.
* Update by hand: `Обновить.bat` (Update), or unpack a new archive over the old folder.

## Keys in game

| Key | Action |
|---|---|
| F6 | Overlay: show or hide its text |
| F5 | Overlay: map reveal off / secret rooms / all special rooms |
| F8 | Dodge hints on or off |
| F7 | Auto-dodge on or off |
| F4 | Auto-dodge settings window: turn options on or off and adjust how the auto-dodge behaves (arrows to choose, Enter to change). The game is not paused while it is open |
| Left Alt (hold) | Auto-dodge does not interfere while held |
| F9 | Show the paths of all projectiles, not only dangerous ones |
| F10 | Show predicted enemy paths |
| F11 | Save a clip of the last 10 seconds (when a hint or the auto-dodge was wrong) |

The switches are remembered between game sessions.

## Settings (`настройки.ini`)

Open it with Notepad. Values are `yes` / `no`. Restart `Играть.bat` after a change.

| Section | Setting | What it does |
|---|---|---|
| `[game]` | `path`, `saves` | Your own game and save folders (empty = find them automatically) |
| `[dodge]` | `enabled` | The whole dodge helper (mod and program) |
| | `auto_dodge` | Allow the auto-dodge (`no` = hints only, F7 does nothing) |
| | `hit_clips` | Save a clip automatically when you get hit |
| | `key_clips` | Save a clip on F11 |
| | `learn` | Learn enemy attacks while you play |
| `[overlay]` | `enabled` | The secret room overlay |
| `[tracker]` | `open_on_start` | Open the tracker when the game starts through `Играть.bat` |
| | `slot` | Save slot 1-3 (empty = the one you played last) |
| `[update]` | `auto` | Install updates automatically on start |

The file is created on the first start; new settings from updates are added to its end automatically.
A disabled mod is switched off the same way the game's mod menu does it (a `disable.it` file in the mod folder).

## Reporting auto-dodge mistakes

The auto-dodge gets better only from real mistakes. When it fails you:

1. Right after the moment, press **F11**. A hit also saves a clip automatically (`_hit` in the file name).
2. The clips are in `dodge\clips\` (small `.jsonl.gz` files). They hold only what the mod sees in the room:
   positions of you, enemies and projectiles. Nothing about you or your PC.
3. Open an [issue](https://github.com/linygany1/isaac-helper/issues) and attach the clip, with a line about what went
   wrong (for example: "auto-dodge pushed me into the corner"). I will look into it and fix it in an update.

`dodge\Проверить клипы.bat` (Check clips) replays all your clips through the dodge logic and shows how many hits the
auto-dodge would avoid.

## Troubleshooting

* **"Dodge: start the game with --luadebug"** in the corner of the screen: the game was not started through `Играть.bat`.
* **"Dodge: waiting for dodge_server.py"**: the program window was closed. Run `Играть.bat` again.
* **The game was not found**: put its folder into `настройки.ini` (`path =` under `[game]`).
* **The tracker cannot find the save**: put the folder with `rep+persistentgamedata1.dat` into `saves =`.

## Credits

* The 100% route: [Neonomi's Dead God route guide](https://docs.google.com/spreadsheets/d/1JIS6TO0zUq8P7eR6KB5GSSu8oUckTOLflxubcwtv_D4)
  ([Russian version of the table](https://docs.google.com/spreadsheets/d/1bIBP86kXOFCPZaIqD9lyEsyCm70LgEXtqGL9zrvAjdA)).
  The tracker follows its order of steps.
* The achievement list and enemy descriptions: [The Binding of Isaac Wiki](https://bindingofisaacrebirth.wiki.gg) (CC BY-SA 3.0).
