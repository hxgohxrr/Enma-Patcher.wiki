## Warnings

Some mods can do more than replace assets:

- **DRM Bypass** files can modify executable code. A hold-to-confirm dialog asks you to verify the source.
- Mods containing **`.dex` / `.smali`** trigger a second hold-to-confirm warning: executable code can hide malware. Review the repository first.

## Remote blocklist

Before downloading, EnmaPatcher fetches a `policy.json` raw file (configurable URL in Settings, always checked) and blocks:

```json
{
  "bannedRepos": ["owner/blocked-repo"],
  "bannedWords": ["stealer", "malware"],
  "bannedPaths": ["secret/path"]
}
```

- `bannedRepos`: exact match, case-insensitive.
- `bannedPaths` / `bannedWords`: substring match on file paths; words are also scanned inside small text files.
- A built-in word list (stealer, malware, trojan, keylogger, phishing, scam, spyware, ransomware, virus, crack) applies even without the remote file. A remote file replaces the word list when it provides its own.

Blocked mods abort the patch: `BlockedRepo:…`, `BlockedPath:…`, `BlockedWord:…`.
