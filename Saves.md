## Overview

The **Saves** screen (main screen button) exports and imports Yo-kai Watch 1 save data: `head.yw` plus the three slots `game0.yw`, `game1.yw`, `game2.yw`, stored under the game's `sram/save/` folder.

## Finding saves

EnmaPatcher searches two locations for a `sram/save` folder containing saves:

| Location | Access |
|---|---|
| `Android/data/<package>/…` (external) | Needs All-files access (grant it from the Saves screen) |
| `/data/data/<package>/…` (internal) | Needs root |

If nothing is found, check the permission first, then tap refresh.

## Export

1. Pick the detected save folder.
2. Tap **Export saves**. Everything in the folder is zipped.
3. Tap **Share .zip** to send it anywhere.

## Import

1. Tap **Choose .zip** and pick a save ZIP. Its files are previewed.
2. Tap **Apply import**.

<Note>
  Only `head.yw` and `gameN.yw` are copied. `main.bin` is always excluded (it binds the save to a device; the game regenerates it). A backup ZIP of your current saves is created automatically before overwriting.
</Note>

ZIPs are accepted with files at the root or under `sram/save/`.
