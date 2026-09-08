## Overview

EnmaPatcher patches the game by replacing files inside the installed APK. The entire process runs on-device without root.

## Pipeline

<Steps>
  <Step title="Target selection">
    The target app is auto-detected from Settings, or picked manually from the installed apps list on the main screen.
  </Step>
  <Step title="Blocklist check">
    A remote `policy.json` raw file is fetched and checked against every mod (banned repos, paths, words), plus a built-in banned-word list. Blocked mods abort the patch with a clear error.
  </Step>
  <Step title="Mod download">
    Each enabled mod is downloaded in order: GitHub repos file-by-file over raw (concurrent, with retry and progress), falling back to zipball; local mods are read from their `.zip`. `include`/`exclude` filters from `enmapatcher.cfg.json` are applied while downloading.
  </Step>
  <Step title="Validation">
    Mods not targeting Android are skipped. Cross-mod conflicts (`uncompatible_mods`) and blocked game versions (`uncompatible_versions`) abort the patch.
  </Step>
  <Step title="APK location">
    The installed target APK (plus split APKs and asset packs) is located via PackageManager.
  </Step>
  <Step title="Smali compilation">
    `smali/` patches from any mod are compiled to DEX and merged into the matching `classesN.dex`.
  </Step>
  <Step title="Patch application">
    The APK is rewritten as ZIP: matching entries are replaced (top-priority mod wins), new files are appended, splits are merged, and the launcher label is patched with the configured app name.
  </Step>
  <Step title="APK signing">
    The result is signed with APK Signature Scheme v2 using a keypair generated on first run and stored in the app's private files.
  </Step>
  <Step title="Output">
    The signed APK is saved to the app's external files. Tap **Install APK** to launch the system installer, or **Share APK** to send it elsewhere.
  </Step>
</Steps>

## Data flow

```
GitHub repo / local .zip (per mod, top = highest priority)
    +-- enmapatcher.cfg.json   (metadata, filters, compat)
    +-- patch files            (downloaded by path)
            |
            v
    EnmaPatcherEngine
            |
            +-- blocklist check (remote policy + built-in words)
            +-- download + include/exclude filter
            +-- platform gate, conflict + version validation
            +-- locate installed APK via PackageManager
            +-- compile smali/ to DEX
            +-- merge files into APK (ZIP replace, priority order)
            +-- patch app name in resources.arsc
            +-- sign with APK Signature Scheme v2
            |
            v
    Output APK  ->  system installer / share
```

## Permissions

| Permission | Reason |
|---|---|
| `INTERNET` | Download mods, configs and blocklist from GitHub |
| `QUERY_ALL_PACKAGES` | Detect the game and list installed apps |
| `REQUEST_INSTALL_PACKAGES` | Launch the APK installer |
| `MANAGE_EXTERNAL_STORAGE` | Read external saves and patch files |
| `READ_EXTERNAL_STORAGE` (≤32) | Pick local files on older Android |
