# Packaging for other installers

Manifests for installers that take the GitHub release files as they are
(no rebuild). Each one has to be published by its own process; nothing
here is used by the release workflow.

## Scoop (Windows): `scoop/peerpayload-connect.json`

Installs without admin rights by unpacking the app from the NSIS
installer. The app keeps its data in the same place as with the regular
installer. Uninstalling removes the `peerpayload://`
registration only if it points at the Scoop copy.

- Published in our own bucket,
  [Aditya-Karn234/scoop-peerpayload](https://github.com/Aditya-Karn234/scoop-peerpayload)
  (`bucket/peerpayload-connect.json` there). Its daily Excavator workflow
  uses `checkver`/`autoupdate` (latest `connect-v*` release and its
  `SHA256SUMS.txt`) to raise the version by itself; the copy here is the
  source to edit for anything else, then copy it over.
- Try a local edit: `scoop install packaging/scoop/peerpayload-connect.json`
- [ScoopInstaller/Extras](https://github.com/ScoopInstaller/Extras) wants a
  maintainer-approved Package Request first, and at least 100 stars and/or
  50 forks (2026-12: 23 stars). Submit there once that's met.

## AUR (Arch Linux): `aur/PKGBUILD`, `aur/.SRCINFO`

`peerpayload-connect-bin` unpacks the AppImage into
`/opt/peerpayload-connect` (no FUSE needed) and adds
`/usr/bin/peerpayload-connect`, a desktop entry with the
`peerpayload://` handler, and the icon.

- Before publishing, replace `<EMAIL>` in the Maintainer line.
- Publish (needs an AUR account with your SSH key):

      git clone ssh://aur@aur.archlinux.org/peerpayload-connect-bin.git
      cp PKGBUILD .SRCINFO peerpayload-connect-bin/
      cd peerpayload-connect-bin && git add . && git commit -m "0.3.0" && git push

- New version: set `pkgver`, reset `pkgrel=1`, update `sha256sums`
  (from the release's `SHA256SUMS.txt`), then
  `makepkg --printsrcinfo > .SRCINFO`, commit and push.
