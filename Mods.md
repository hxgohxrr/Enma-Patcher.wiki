## Overview

The **Mods** section in Settings holds every mod and its application order. Mods on **top** have higher priority and overwrite files from mods below.

## Adding mods

| Button | What it does |
|---|---|
| **Add repo** | Adds a public GitHub repo (`owner/repo` + branch). Downloaded on every patch. |
| **Import .zip** | Imports a local `.zip` file. Its contents are previewed before adding. |

Tapping **View files** on a card lists what the mod contains (remote file list or ZIP entries), so you can verify an import before patching.

## Managing the list

- **Enable/disable** a mod with its switch. Disabled mods are ignored.
- **Move up/down** to change priority. The merge applies bottom mods first, top mods last.
- **Delete** removes the mod from the list.

<Note>
  If you delete every mod, the legacy single-repo settings are used as fallback when present.
</Note>

## Badges

Each card shows badges read from the mod's `enmapatcher.cfg.json`:

| Badge | Meaning |
|---|---|
| `Android` / `iOS` | Target platforms |
| License text | The `License` field, e.g. MIT License |
| **AI Usage Present** | The mod declares `ai_content: true` |
| `Rec.: x.y.z` | The `recommended_version` |
| **3DS** / **Switch** [1.4 Only] | Mod origin detected from 3DS/Switch layouts (Viola/YWML) |
| **Uses IPS patches** [1.4 Only] | The mod ships `patches/*.ips` |
| **Brings sub-mods** [1.4 Only] | The mod links repos via `mods/mods.json` |
| **No issues** | No platform, version or conflict problems detected |

Ignored mods (`enmaignore`) show a red warning instead of badges [1.4 Only].

Problems appear in red under the badges: platform mismatch, `Conflicts with …`, or `Version … unsupported`. Conflicting or version-blocked mods abort the patch — fix the list before retrying.

## Pre-patch warning [1.4 Only]

If any enabled mod uses IPS patches or brings sub-mods, a hold-to-confirm dialog appears before patching. Ignored mods always abort the patch with `ModIgnored`.
