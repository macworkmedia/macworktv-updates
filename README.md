# macworktv-updates

MacworkTV Live in-app update manifest + APK releases.

- `update.json` is the update manifest the app reads from https://app.macwork.tv/update.json (GitHub Pages, custom domain via `CNAME`).
- APKs are attached to GitHub Releases, e.g. `https://github.com/macworkmedia/macworktv-updates/releases/download/v10.2/MacworkTV-Live-v10.2.apk`.

To publish a new version: upload the signed APK to a new release tagged `vX.Y`, then update `versionCode`, `versionName`, `apkUrl` and `notes` in `update.json`.
