## Overview

EnmaPatcher downloads patch files from public GitHub repositories and local `.zip` files. The repository layout must mirror the internal path structure of the game APK.

## Repository structure

Each file you place in the repository replaces the corresponding entry inside the APK at the same path.

```
your-repo/
    enmapatcher.cfg.json      # patch metadata (optional)
    assets/
        boot/
            title.png
        data/
            item_names.bin
    res/
        raw/
            strings.dat
```

<Note>
  Paths are matched exactly and case-sensitively. Open the game APK with any ZIP tool to find the correct internal paths.
</Note>

## enmapatcher.cfg.json

Place this file at the root of your repository (or mod ZIP). It is optional, but recommended.

```json
{
  "appName": "English Patch v1.2",
  "include": ["assets/data/event"],
  "exclude": ["assets/data/mov"],
  "platforms": { "Android": true, "iOS": false },
  "recommended_version": "1.0.13",
  "tested_versions": ["1.0.11", "1.0.13"],
  "uncompatible_versions": [],
  "compatible_mods": [],
  "uncompatible_mods": [],
  "ai_content": false,
  "License": "MIT License"
}
```

Trailing commas in JSON are supported.

### File filters

<ParamField body="include" type="string[]">
  Only these paths are downloaded and applied. Empty = everything. Prefix match, e.g. `assets/data/event` covers the whole folder.
</ParamField>

<ParamField body="exclude" type="string[]">
  These paths are never downloaded nor applied. Wins over `include`. Use it to skip heavy folders and speed up patching.
</ParamField>

<ParamField body="include_Android / exclude_Android / include_iOS / exclude_iOS" type="string[]">
  Platform-specific filters, added on top of `include`/`exclude`. The app currently patches on Android.
</ParamField>

### Platforms

<ParamField body="platforms" type="object">
  `{ "Android": true/false, "iOS": true/false }`. Mods not targeting Android are skipped (not an error). If the whole object is missing, the mod applies everywhere.
</ParamField>

### Identity and versions

<ParamField body="appName" type="string">
  Shown in EnmaPatcher and applied to the patched APK's launcher label (unless the user sets a custom name in Settings).
</ParamField>

<ParamField body="currentLabel" type="string">
  Override for the original app label if auto-detection fails (e.g. locale mismatch).
</ParamField>

<ParamField body="version" type="string">
  Patch version. Shown in the update banner when newer than the installed patcher.
</ParamField>

<ParamField body="recommended_version" type="string">
  Game version the mod targets, e.g. `"1.0.13"`. Displayed as a badge.
</ParamField>

<ParamField body="tested_versions" type="string[]">
  Game versions the author tested. Informational.
</ParamField>

<ParamField body="uncompatible_versions" type="string[]">
  Game versions that must not use this mod. Patching aborts with `GameVersionBlocked` if the installed game matches.
</ParamField>

### Mod compatibility

<ParamField body="compatible_mods" type="string[]">
  Repos (`owner/repo`) known to work alongside this mod. Informational.
</ParamField>

<ParamField body="uncompatible_mods" type="string[]">
  Repos (`owner/repo`) that conflict with this mod. If both are enabled, patching aborts with `ModConflict`.
</ParamField>

### Transparency

<ParamField body="ai_content" type="boolean">
  Set `true` if the mod contains AI-generated content. Shows an **AI Usage Present** badge.
</ParamField>

<ParamField body="License" type="string">
  License name, e.g. `"MIT License"`. Shown as a badge on the mod card.
</ParamField>

## IPS patches [1.4 Only]

Place Lunar IPS files under a top-level `patches/` folder. The sub-path mirrors the target, minus the `.ips` suffix:

```
your-repo/
    patches/
        assets/data/values.bin.ips   # patches assets/data/values.bin
```

Patches apply after full-file replacements, bottom mod first so the top mod wins overlaps. Out-of-range patches are skipped. `patches/` itself is never merged into the APK.

## Linked sub-mods [1.4 Only]

A `mods/mods.json` file can pull other repos as sub-mods, placed right below the parent (the parent keeps priority):

```json
{ "mods": ["owner/repo@branch", { "repo": "owner/other", "branch": "main" }] }
```

A bare array works too. Cycles are skipped, depth is limited to one level.

## Ignored mods [1.4 Only]

A file named `enmaignore` anywhere in the mod blocks it: patching aborts with `ModIgnored` instead of using it.

## 3DS and Switch mods [1.4 Only]

Mods made for [Viola](https://github.com/SuperTavor/Viola) and [YWML](https://github.com/SuperTavor/YWML) layouts are detected by content (`luma/`, `titles/`, `00040000*`, `.3dsx`/`.cia` for 3DS; `atmosphere/`, `contents/`, `0100*`, `.nsp`/`.xci` for Switch) and badged **3DS** / **Switch**. If they ship an `enmapatcher.cfg.json`, it is honored like any other mod.

## Adding the repo in the app

Add the mod in **Settings → Mods** with the **Add repo** button:

| Field | Description | Example |
|---|---|---|
| Repo | `owner/repository` | `hxgohxrr/YW1MESP` |
| Branch | Branch to download from | `main` |

The repository must be **public**. Large repos (300 MB+) are downloaded file-by-file with progress and retry.

## New files

If a file in the repository does not exist in the original APK, it is appended as a new entry. Use this to add new assets.

## Recommended layout

```
your-repo/
    enmapatcher.cfg.json    # patch name and metadata
    assets/                 # game assets to replace
    res/                    # compiled resources to replace
    README.md               # your patch documentation (ignored by the app)
```
