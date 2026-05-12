# Fork Notes — custom embed allowlist + Personal Team build

This fork rebuilds `chocoford/ExcalidrawZ` against a patched
[`Raj1v/excalidraw@feat/custom-embed-allowlist`](https://github.com/Raj1v/excalidraw/tree/feat/custom-embed-allowlist)
so the Web Embed feature permits `media.studyflash.com` (and any other
domains listed in `VITE_EXCALIDRAW_EXTRA_EMBED_DOMAINS` at web-bundle build
time). It also switches signing to ad-hoc + Personal Team so it builds
without a paid Apple Developer account.

## What changed

| File | Change | Reason |
|---|---|---|
| `ExcalidrawZ.xcodeproj/project.pbxproj` | `com.chocoford.excalidraw` → `com.rajiv.excalidraw` (4 bundle-ID occurrences) | Side-by-side install with the App Store ExcalidrawZ; Personal Team owns its own bundle namespace |
| `ExcalidrawZ/ExcalidrawZ.entitlements` | Removed iCloud (`com.apple.developer.icloud-*`, `com.apple.developer.ubiquity-*`) and push (`aps-environment`, `com.apple.developer.aps-environment`) entries | Personal Team can't sign these. The Sparkle `mach-lookup.global-name` temporary-exception is kept. File sync across devices is disabled in this build. |

`ExcalidrawZ/ExcalidrawZTests` and `ExcalidrawZUITests` still use the
`com.chocoford.*` prefix — they're not part of the main app build and don't
need updating.

## Untracked files needed for build (not in git)

- `ExcalidrawZ/Config/Overrides.xcconfig` — `DEVELOPMENT_TEAM = 8RG62QZ9G5` (Frederik Rajiv Manichand). Recreate per chocoford's `README.md`.
- `Config/Secrets.plist` — stub with `COLLAB_URL` (collaboration feature isn't used in this fork build):
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
  <plist version="1.0">
  <dict>
    <key>COLLAB_URL</key>
    <string>https://excalidraw.com/</string>
  </dict>
  </plist>
  ```
- `ExcalidrawZ/Resources/excalidraw-latest/` — the patched web bundle. Produced by building the [excalidraw fork](https://github.com/Raj1v/excalidraw/tree/feat/custom-embed-allowlist) and copying `excalidraw-app/build/*` here.

The `excalidraw-latest/` path is hard-coded in `ExcalidrawZ/Utils/ExcalidrawServer.swift:62` and shipped as a folder reference in `ExcalidrawZ.xcodeproj`.

## Rebuild workflow

```bash
# 1. Build the patched web bundle in the excalidraw fork
cd ~/repos/excalidraw
git checkout feat/custom-embed-allowlist
VITE_EXCALIDRAW_EXTRA_EMBED_DOMAINS=media.studyflash.com yarn build

# 2. Sync it into ExcalidrawZ's resource folder
cd ~/repos/ExcalidrawZ
rsync -a --delete ~/repos/excalidraw/excalidraw-app/build/ \
  ExcalidrawZ/Resources/excalidraw-latest/

# 3. Build & install the Mac app (ad-hoc signing, Personal Team)
xcodebuild -project ExcalidrawZ.xcodeproj \
  -scheme ExcalidrawZ \
  -configuration Release \
  -destination 'generic/platform=macOS' \
  -derivedDataPath /tmp/ExcalidrawZ-build \
  -skipPackagePluginValidation \
  -skipMacroValidation \
  CODE_SIGN_STYLE=Manual \
  CODE_SIGN_IDENTITY=- \
  DEVELOPMENT_TEAM="" \
  PROVISIONING_PROFILE_SPECIFIER="" \
  build

rm -rf /Applications/ExcalidrawZ-fork.app
cp -R /tmp/ExcalidrawZ-build/Build/Products/Release/ExcalidrawZ.app \
  /Applications/ExcalidrawZ-fork.app
```

## First launch

macOS Gatekeeper will refuse to open an ad-hoc-signed app from a
double-click. To bypass once:

1. Open Finder → `/Applications/`
2. Right-click `ExcalidrawZ-fork.app` → **Open**
3. Confirm "Open" in the security dialog

After this, subsequent launches work normally.

## Rebasing onto chocoford's upstream

```bash
git fetch upstream
git rebase upstream/main
```

Likely conflicts:
- **`ExcalidrawZ.xcodeproj/project.pbxproj`** if chocoford changes bundle IDs or signing settings. Re-run the sed: `sed -i '' 's/com\.chocoford\.excalidraw/com.rajiv.excalidraw/g' ExcalidrawZ.xcodeproj/project.pbxproj`
- **`ExcalidrawZ/ExcalidrawZ.entitlements`** if upstream adds new capabilities. Re-strip iCloud/push.

After rebase, re-run the rebuild workflow above.

## Branch

`feat/custom-embed-allowlist`. Patch on the excalidraw web bundle is at:
[`Raj1v/excalidraw` `feat/custom-embed-allowlist`](https://github.com/Raj1v/excalidraw/tree/feat/custom-embed-allowlist).
