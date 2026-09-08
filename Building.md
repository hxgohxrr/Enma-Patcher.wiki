## Prerequisites

- JDK 17 or higher
- Android SDK with API 34
- A GitHub Personal Access Token with `read:packages` scope (for the ReVanced dependency)

## Setup

1. Clone the repository.
2. Add your GitHub Packages credentials to `~/.gradle/gradle.properties`:

```
gpr.user=YOUR_GITHUB_USERNAME
gpr.key=YOUR_GITHUB_TOKEN
```

3. For release signing, create a `.env` file at the project root:

```
KEYSTORE_PASSWORD=your_password
KEY_PASSWORD=your_password
KEY_ALIAS=your_alias
```

4. Place the corresponding `keystore.jks` at the project root.

## Build

```
# Debug (no signing setup needed)
./gradlew assembleDebug

# Release (signed, needs .env + keystore.jks)
./gradlew assembleRelease
```

Output is in `app/build/outputs/apk/`.

## CI

`.github/workflows/android.yml` builds the debug APK on every push and pull request to `main` and uploads it as an artifact. It needs two repository secrets:

| Secret | Content |
|---|---|
| `GPR_USER` | GitHub username |
| `GPR_KEY` | Personal Access Token with `read:packages` |

Without them the build fails with `401 Unauthorized` on the ReVanced packages.

## Architecture

| Component | Description |
|---|---|
| `MainViewModel` | App state, settings persistence, mod/save management |
| `EnmaPatcherEngine` | Patch pipeline: policy, download, validate, merge, sign |
| `GithubPatchSource` | Raw + zipball downloads, local ZIP reader |
| `ModPolicyChecker` | Remote and built-in blocklist enforcement |
| `SaveManager` | SRAM save discovery, export, import |
| `ApkBundleProcessor` | Installed APK and split discovery |
| `ApkPatcher` | ZIP entry replacement and merge |
| `ApkSigner` | v2 signing key management |
| `SmaliDexPatcher` | `smali/` → DEX compilation |
