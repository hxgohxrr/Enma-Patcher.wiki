EnmaPatcher patches Yo-kai Watch 1 Smartphone (`jp.co.level5.yws1`) by downloading replacement files from a configurable GitHub repository and applying them to the installed game APK. No root access required.

## Features

- Detects the installed game automatically via PackageManager
- Downloads patch files from any public GitHub repository and branch
- Applies patches via ZIP entry replacement
- Signs the output APK with a generated v1 JAR signature
- Supports Spanish and English, with manual language switching in Settings
- Dark theme

## Requirements

<CardGroup cols={2}>
  <Card title="Android 7.0+" icon="mobile">
    Minimum API level 24. Works on physical devices and emulators.
  </Card>
  <Card title="Game installed" icon="gamepad">
    Yo-kai Watch 1 Smartphone (`jp.co.level5.yws1`) must be installed before patching.
  </Card>
  <Card title="Internet" icon="wifi">
    Required to download the patch files and config from GitHub.
  </Card>
  <Card title="Storage" icon="hard-drive">
    Temporary space for the patched APK is used from the app cache.
  </Card>
</CardGroup>

## Quick start

<Steps>
  <Step title="Install EnmaPatcher">
    Install the APK on your Android device.
  </Step>
  <Step title="Install the game">
    Make sure Yo-kai Watch 1 Smartphone is installed. The Patch button will be disabled until the game is detected.
  </Step>
  <Step title="Configure the patch source (optional)">
    Open Settings to change the GitHub repository or branch. Defaults point to the Make a Dream patch.
  </Step>
  <Step title="Patch">
    Tap Patch. EnmaPatcher downloads the files, applies them, and signs the result. When done, tap Install APK.
  </Step>
</Steps>

## Community

Join the Make a Dream Discord for support, updates, and patch discussion.

[Join the Make a Dream community](https://discord.gg/83Sn6hAyVP)