## Existing languages

| Language | Folder | Status |
|---|---|---|
| Spanish | `app/src/main/res/values/` | Default |
| English | `app/src/main/res/values-en/` | Complete |
| French | `app/src/main/res/values-fr/` | Complete |
| Italian | `app/src/main/res/values-it/` | Complete |
| Japanese | `app/src/main/res/values-ja/` | Complete |
| Portuguese (BR) | `app/src/main/res/values-pt-rBR/` | Complete |

## Dynamic locales

Languages are discovered automatically: every `values-*` folder is packaged (see `resourceConfigurations` in `app/build.gradle.kts`) and listed in Settings with its native name. Each locale only needs to provide one label string:

```xml
<string name="language_local">Français</string>
```

No code changes are required to add a language.

## Adding a new language

<Steps>
  <Step title="Create the resource folder">
    Create a new folder under `app/src/main/res/` using the standard Android language qualifier.

    | Language | Folder |
    |---|---|
    | German | `values-de/` |
    | Korean | `values-ko/` |
    | Chinese (Simplified) | `values-zh/` |
  </Step>

  <Step title="Create strings.xml">
    Copy the English strings file into the new folder and translate every value. Do not translate the `name` attributes — only the text content. Include `language_local` with the native language name.
  </Step>

  <Step title="Build and test">
    Run `./gradlew assembleDebug`, install on a device, switch to the new language in Settings, and verify all strings display correctly.
  </Step>
</Steps>

## Format specifiers

Some strings contain format arguments. Preserve them exactly in translations.

| Specifier | Type | Example keys |
|---|---|---|
| `%1$s`, `%2$s`, `%3$s` | String | `patches_label`, `install_hint`, `step_download_mod`, `mod_issue_conflict` |
| `%1$d`, `%2$d` | Integer | `step_apply_patches_desc`, `saves_import_done` |

## Notes

<Warning>
  Do not translate `app_name`. Keep it as `EnmaPatcher` in all languages.
</Warning>

- If a string is missing from a language file, Android automatically falls back to the default (Spanish).
