# Scoop bucket for ArkMD

[ArkMD](https://github.com/cj0r/arkmd) is a lightweight Markdown viewer and editor for Windows, Linux and Android.
This bucket installs the Windows version with [Scoop](https://scoop.sh).

```powershell
scoop bucket add arkmd https://github.com/cj0r/scoop-arkmd
scoop install arkmd/arkmd
```

Update with `scoop update arkmd`, remove with `scoop uninstall arkmd`.

## Notes

- Scoop unpacks the release installer and does not run it, so the SmartScreen warning that the installer shows when you run it
  yourself does not apply. The installer is not code-signed; the file's SHA-256 is checked against the value in the manifest, which comes from `SHA256SUMS.txt` of the release.
- Because the installer is not run, ArkMD is not registered as the default program for `.md` files and has no entry in
  Windows' installed apps list. Use the installer from the [releases page](https://github.com/cj0r/arkmd/releases) if you want those.
- ArkMD keeps its settings, recent files and history in your user profile, not in the Scoop folder, so they stay when you update or reinstall.
- ArkMD's own update check is off by default. Scoop is the way to update this installation.

The manifest is updated for each ArkMD release. Report problems with the manifest in this repository, and problems with the app at
[cj0r/arkmd](https://github.com/cj0r/arkmd/issues).
