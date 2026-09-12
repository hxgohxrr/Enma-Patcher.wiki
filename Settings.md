## Target app (main screen)

| Control | What it does |
|---|---|
| **Automatic** | Uses the default package `jp.co.level5.yws1`. |
| **Manual** | Pick any installed app (searchable list) as patch target. Ideal for patches that change package, e.g. yw1 → yw2. |

The detection card below shows whether the effective target is installed.

## Settings reference

### Mods

Add, import, reorder, enable/disable and delete mods. See [Mods](Mods).

### App name

Custom launcher name for the patched APK. Empty = use the top mod's `appName`. The mod value is shown as placeholder.

### Blocklist URL

Raw GitHub file with banned repos and words, checked on every patch. See [Security](Security).

### GitHub token [1.4 Only]

Optional personal token used only for downloading. Raises GitHub rate limits from 60 to 5000 requests per hour — recommended if you hit `TreeListFailed:403`.

### Crash logs [1.4 Only]

If the app ever dies, the next launch shows a crash screen with the log ready to share, plus a pending-log banner on the main screen. Every failed patch also writes a `patch_*.log` with steps and settings summary. Logs live in app external files under `crashlogs/` (max 20, oldest pruned).

### Auto install

Launch the system installer automatically when patching finishes.

### Backup original APK

Saves a copy of the untouched APK before patching, optionally to a custom folder. Reinstall it anytime from the main screen.

### DRM Bypass

`.drmb` file for the Play Store version (splits + license bypass). Triggers a hold-to-confirm security warning.

### Language

System default or one of the packaged languages. New languages appear automatically; each locale provides its native name.

### Save

Persists everything and returns to the main screen. Note: the manual target selection is saved separately and kept.
