# Cornerstone Capture

![Cornerstone Capture](assets/banner.png)

A recording indicator and clip shelf for the Omarchy status bar. It shows when you
are recording, arms and saves a replay clip buffer, and lists your recent clips and
recordings.

## Screenshots

<img src="assets/screenshots/panel.png" alt="The Cornerstone Capture panel with record, save clip, replay buffer and recent clips" width="360">

The panel on the author's desktop: record, save the last 15 seconds, replay buffer and recent clips.

Taken on the author's Omarchy desktop with real data.

## What it does

- **Bar icon**: a camera glyph. A green dot means the replay buffer is armed. While
  recording, a red timer (`M:SS`) shows the elapsed time.
- **Clicks**: left click opens the drawer. Right click saves a replay clip, or toggles
  recording when the replay buffer is not available. Middle click toggles screen
  recording.
- **Drawer**: Start or Stop Recording, Save Clip and a replay buffer toggle (when the
  buffer is supported), and the ten most recent clips and recordings with play, copy
  path and open folder.

## Requirements

The recording itself is done by a separate `cornerstone-capture` command. That command
is **not part of this plugin**. It is part of the Cornerstone desktop, so you need it
on your PATH before this plugin can start or stop anything. If it is missing, the
drawer says so.

| Needed | For | Notes |
|---|---|---|
| `cornerstone-capture` command | start, stop, save clip, settings | part of the Cornerstone desktop, not in this repo |
| `gpu-screen-recorder` | recording and the replay buffer | the replay buffer also needs a `cornerstone-clips` user service |
| `wf-recorder` | recording without a replay buffer (used on machines without `gpu-screen-recorder`) | optional |
| `python3`, `xdg-open`, `wl-copy`, `pgrep` | the clip list, open folder, copy path, idle check | normally present on Omarchy |

## Install

Needs an Omarchy shell with plugin support.

```sh
omarchy plugin add https://github.com/KushBeaverTTV/cornerstone-capture.git --enable
```

## Configure

The recording settings are read from `~/.config/cornerstone-capture/config`
(or `$XDG_CONFIG_HOME/cornerstone-capture/config`). These keys are read here:

| Key | Default | Meaning |
|---|---|---|
| `CLIP_SECONDS` | `30` | how many seconds the replay buffer keeps |
| `RECORD_AUDIO` | `focused-app` | audio source shown in the drawer |
| `RECORD_DIR` | `~/Videos` | folder for recordings |
| `CLIP_DIR` | `RECORD_DIR/Clips` | folder for saved clips |

The panel's Settings action runs `cornerstone-capture settings`.

## Troubleshooting

- **"Needs the cornerstone-capture command on your PATH".** Install the command and
  make sure `command -v cornerstone-capture` finds it in a terminal. Restart the shell.
- **The drawer shows "Record Screen" and no replay buffer.** The replay buffer needs
  `gpu-screen-recorder` and a `cornerstone-clips` user service. Without them, recording
  still works through the CLI.
- **No clips are listed.** Clips are read from the folder in `CLIP_DIR`, and
  recordings from `RECORD_DIR`. Check the config file.

## Tests

```sh
node tests/run.js
```

The tests cover the status and clip-list parsing. They do not start a recording.

## Where this came from

Part of the Cornerstone set of Omarchy shell plugins by Kush Beaver Productionz. The
clip list is read from the same config file the CLI uses.

## Not finished

- Not run with `wf-recorder` on this machine (it is not installed here).
- The recording flags live in the `cornerstone-capture` command, which is not in this
  repo, so they are not checked here.
- Not run on a second monitor. The recording pill on another monitor is written but
  not checked in this pass.

## Licence

MIT. See [LICENSE](LICENSE).
