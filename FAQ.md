## Download looks stuck

Large repos download thousands of files with a live counter per mod. If it barely moves, the repo likely contains heavy folders: add them to `exclude` in `enmapatcher.cfg.json` (e.g. videos) and retry.

## Local ZIP crashes or fails

- Very large entries (over 1 GB) are rejected with `EntryTooLarge` instead of crashing — split the mod.
- `EmptyModZip` means the ZIP yielded no usable files: check it contains patch paths at root (a single top folder is handled, nested structures are not).
- ZIPs whose first entry is a folder used to get their paths mangled; current builds only strip a top folder shared by every entry.

## 401 Unauthorized when building

No longer applies: the unused `revanced-patcher` dependency was removed, so no GitHub token is needed to build. If you still see 401s, run `git pull` — your checkout predates the fix.

## Install is blocked

- A signature mismatch with the installed game requires uninstalling it first (the app guides you).
- Allow **Install unknown apps** for EnmaPatcher when the system asks.

## Patch aborts with a policy error

`BlockedRepo` / `BlockedPath` / `BlockedWord` come from the remote blocklist or the built-in word list — the mod is not allowed. `ModConflict` / `GameVersionBlocked` come from the mod's own `uncompatible_mods` / `uncompatible_versions` — adjust the mod list. `ModIgnored` [1.4 Only] means the mod ships an `enmaignore` file and can never be used — remove or disable it.

## No saves found

Grant **All-files access** from the Saves screen button, then refresh. Internal paths additionally need root. Only folders containing `head.yw` or `gameN.yw` are listed.

## Which Android versions work?

EnmaPatcher needs Android 7.0 (API 24) or higher, physical or emulated. The output APK keeps the game's own version metadata.

## A mod is skipped

A step reading `Skipped: not for Android` means the mod's `platforms` object disables Android. Either remove the mod or ask its author.
