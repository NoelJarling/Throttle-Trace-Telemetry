# Throttle Trace Telemetry

An unofficial mod for [Throttle Trace](https://store.steampowered.com/app/4535730/) that records your laps, plus a page that compares them in the browser.

- **`mods/telemetry/mod.gd`** records your car on every physics step: inputs, speed, slip angle, wheel spin, grip, control, tire grip, position, gear, rpm and more. Each session becomes one log file in `Documents/Throttle Trace/telemetry/`. Only completed laps are saved, with their lap time, sector times and wing setup.
- **`mods/telemetry/analysis.html`** reads that folder and shows, per track: a lap table with sector times, a time delta chart against a reference lap, one chart per channel you choose, a track map of the selected laps and the values at the mouse position.

Built for Throttle Trace v0.42.0 (Godot 4.7.2). Game updates may break it.

## Install

### 1. Install the mod loader

The game has no built-in mod support. Install the [Throttle Trace Mod Loader](https://github.com/NoelJarling/Throttle-Trace-Mod-Loader) first, including the `--enable-mods` launch option.

### 2. Copy `mods/` into the game's user data folder

| OS      | User data folder                                    |
|---------|-----------------------------------------------------|
| Linux   | `~/.local/share/godot/app_userdata/Throttle Trace/` |
| Windows | `%APPDATA%\Godot\app_userdata\Throttle Trace\`      |

Afterwards the user data folder should look like this:

```
Throttle Trace/            (user data folder)
├── mod_loader/
│   └── mod_loader.gd
├── mods/
│   └── telemetry/
│       ├── mod.gd
│       └── analysis.html
```

The logs are written to your Documents folder, not the user data folder, because Chrome doesn't let the page open folders under `~/.local/share`. The mod creates the folder on first start:

```
Documents/
└── Throttle Trace/
    └── telemetry/
        └── <date>_<track>_<session>_<driver>.ttlog
```

## Usage

1. Drive. Every completed lap is written to the session's log when you cross the line.
2. Open `mods/telemetry/analysis.html` in your browser and click **Choose folder**. Pick `Documents/Throttle Trace/telemetry/`.
3. Pick a track, then select laps in the sidebar. The fastest selected lap is lap A and the reference for the delta; click a lap's tag in the table to use another lap as the reference.
4. Drag across a chart to zoom into part of the lap, double-click to zoom out.
5. The map and cursor panels can be unpinned to float at the top of the page making it easier to read and compare values from the charts

The page reads the folder once. To see laps driven since then, click **Change folder** or reload the page.

Chrome, Edge and other Chromium browsers remember the folder between visits. Other browsers ask for it every time. The page needs an internet connection to load its libraries.

Telemetry is recorded in sessions. Every race or time trial session will create a new session file after the first lap is completed. Restarting a session will not write a new session file. Session files can be shared with others. Drop session files from other people into `Documents/Throttle Trace/telemetry/` to compare.

Only completed laps will be recorded. Resetting during time trial will discard all data recorded for that lap.

### Throttle and brake channels

Throttle and brake have multiple channels. The following examples are based on the throttle input but brake input works the same.

Each channel takes more configuration options from the settings menu into account.

`throttle raw → throttle after sensitivity → throttle after damping → throttle`

| Channel                | Value                                                                                                   |
|------------------------|---------------------------------------------------------------------------------------------------------|
| Throttle raw           | The raw throttle value read from the input device                                                       |
| Throttle after sensitivity | The throttle value after the "Throttle Sensitivity" setting is applied                                  |
| Throttle after damping | The throttle value after the "Throttle Sensitivity" and "Throttle Dampening" settings are applied       |
| Throttle               | The final throttle value used by the game. Includes sensitivity, dampening, traction control and pedal assist |

## Uninstall

Delete `mods/telemetry/` from the user data folder. Your logs stay in `Documents/Throttle Trace/telemetry/` until you delete that folder too.

## Libraries

The page loads these libraries from [jsDelivr](https://www.jsdelivr.com/) and its fonts from Google Fonts:

- [Alpine.js](https://alpinejs.dev/) for the page's interactivity
- [uPlot](https://github.com/leeoniya/uPlot) for the charts
- [idb-keyval](https://github.com/jakearchibald/idb-keyval) to remember the telemetry folder between visits
