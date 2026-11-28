# TriptoAfsin's Scoop bucket

[Scoop](https://scoop.sh) manifests for apps by TriptoAfsin.

```powershell
scoop bucket add triptoafsin https://github.com/TriptoAfsin/scoop-bucket
scoop install triptoafsin/plugged
```

| App | |
|---|---|
| `plugged` | [Plugged](https://github.com/TriptoAfsin/plugged): see what's plugged into your computer, how it's connected, and whether it runs at full speed |

Scoop installs the portable build for your account, with no administrator prompt. You get a Start menu shortcut (Scoop Apps › Plugged) and the `plugged` command in your terminal (`plugged list`). `scoop update plugged` picks up new releases. Settings live in `%APPDATA%\Plugged`, so updates and reinstalls keep them. Windows on Arm runs the x64 build.

## How the manifest stays current

`.github/workflows/update.yml` runs every hour (and right after a Plugged release, when Plugged's `PACKAGES_TOKEN` is set). It fills in the template from [`packaging/scoop/plugged.json`](https://github.com/TriptoAfsin/plugged/blob/main/packaging/scoop/plugged.json) with the latest release's version, URL and SHA-256, installs it with Scoop on a Windows runner, and commits it only if the install, the `plugged` command, the shortcut and the uninstall all work. Edit the template in the Plugged repo, not `bucket/plugged.json`.

GitHub turns off scheduled workflows in a repository with no activity for 60 days. If that happens, re-enable Update under Actions.
