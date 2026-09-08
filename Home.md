EnmaPatcher patches Yo-kai Watch 1 Smartphone (`jp.co.level5.yws1`) by downloading replacement files from GitHub repositories or local ZIPs and applying them to the installed game APK. No root required.

## Features

- Multiple mods at once, with priority order (top overrides bottom)
- GitHub repos and local `.zip` imports, with file preview
- Per-file downloads that support repos over 300 MB
- Remote blocklist checked on every patch (banned repos, words, paths)
- Save exporter/importer (`head.yw` + `game0-2.yw`, `main.bin` excluded, auto-backup)
- Manual or automatic target app selection (patch `yw1`, `yw2`, …)
- Configurable app name (mod `appName` or your own)
- Mod badges: platforms, license, AI content, recommended version, health
- Six languages with dynamic locale picker, dark theme

## Requirements

<CardGroup cols={2}>
  <Card title="Android 7.0+" icon="mobile">
    Minimum API level 24. Works on physical devices and emulators.
  </Card>
  <Card title="Game installed" icon="gamepad">
    The target game must be installed before patching (auto-detected or picked manually).
  </Card>
  <Card title="Internet" icon="wifi">
    Required to download patch files, configs and the blocklist from GitHub.
  </Card>
  <Card title="Storage" icon="hard-drive">
    Temporary space for downloads and the patched APK, plus optional backups.
  </Card>
</CardGroup>

## Quick start

<Steps>
  <Step title="Install EnmaPatcher">
    Install the APK on your Android device.
  </Step>
  <Step title="Install the game">
    Make sure the target game is installed. Pick it automatically or manually on the main screen.
  </Step>
  <Step title="Add mods">
    Open Settings and add GitHub repos or import `.zip` files. Order them by priority.
  </Step>
  <Step title="Patch">
    Tap Patch. EnmaPatcher checks the blocklist, downloads every mod, validates them, merges, signs and outputs a ready-to-install APK.
  </Step>
</Steps>

## Community

Join the Discord for support, updates, and patch discussion.

[Join the community](https://discord.gg/83Sn6hAyVP)
