# Comp's POS — Public Update Feed

This repository is the **public update feed** for **Comp's POS** (the app source lives in the private repo
[`FloroCompeJR/comps-pos`](https://github.com/FloroCompeJR/comps-pos)).

It contains **only**:

- `updates/update_manifest.json` — latest version, release notes, installer SHA-256/size and download link
- **Releases** → `CompsPOS-Setup-<version>.exe` installers

No source code, store data, databases, backups, settings or customer information are stored here.

## Feed URL (put this in Comp's POS)

```
https://raw.githubusercontent.com/FloroCompeJR/compspos-updates/main/updates/update_manifest.json
```

In Comp's POS: **Settings → App Updates → Update feed URL** → paste the link → **Save**. This URL is also
the built-in default for new builds, so usually nothing needs to be typed. Then use **🔍 Check for Updates
Now** (the POS also checks on start and every hour by default). Each POS chooses **⬆ Update Now** or
**Stay on current version**; all data and settings are kept and a backup is made before installing.

## How updates are published

**Automatic (recommended):** in the source repo, bump the version + README changelog, commit, then push a
version tag `vX.Y.Z`. The **Release** GitHub Actions workflow then:

1. runs the test suite;
2. builds the Windows installer (`CompsPOS-Setup-X.Y.Z.exe`) with PyInstaller + Inno Setup;
3. extracts the release notes from the README changelog;
4. creates a GitHub Release in this repository with the installer attached;
5. commits the new `updates/update_manifest.json` to `main`.

**Manual fallback (Windows 11):**

```bat
packaging\build_windows.bat
packaging\build_installer.bat
python packaging\extract_release_notes.py --version X.Y.Z --out release_notes.txt
python packaging\make_update_manifest.py --version X.Y.Z --notes-file release_notes.txt ^
    --windows dist\CompsPOS-Setup-X.Y.Z.exe ^
    --windows-url https://github.com/FloroCompeJR/compspos-updates/releases/download/vX.Y.Z/CompsPOS-Setup-X.Y.Z.exe ^
    --out updates\update_manifest.json
```

Attach `CompsPOS-Setup-X.Y.Z.exe` to a new Release tagged `vX.Y.Z` in this repo and commit
`updates/update_manifest.json` to `main`.

## Notes

- GitHub's `raw.githubusercontent.com` caches files for a few minutes — after publishing, wait ~5 minutes
  if “Check Now” still shows the old version.
- Keep old Release assets available while older versions are still in use.
- Do **not** port-forward or expose anything else from here; this repo only serves public update files.
