# PeerPayload: open-source launch decisions

Decisions made while open-sourcing PeerPayload and preparing PeerPayload
Connect's first public release, with the reasoning at the time. Newest last.
A decision that changes later gets a new entry that says what it replaces;
old entries stay.

## Phases

| Phase | What | Status |
|---|---|---|
| 0 | Decisions: repository, license, hosting, signing, builds | Done 2026-11-10 |
| 1 | Open-source ready: license and notices, one `main`, README and docs, security scanning and fixes, Electron upgrade, Android background work | Done 2026-11-11 |
| 2 | Three real builds (Android APK, Windows EXE, Linux AppImage) and a release workflow | Done 2026-11-11 |
| 3 | First public release, download tracking, landing page | Done 2026-11-11 (page live once Pages is enabled) |
| 4 | Launch: demo, hosting upgrade, r/SideProject first, then wider | In progress (posted 2026-11-11) |
| 5 | Later: Google Play, F-Droid, Flathub, more connection options | Not started |

## Decisions

### D1. A separate public repository, with filtered history (2026-11-10, replaced by D6)

Connect is published as its own repository, `peerpayload-connect`, containing
only what Connect needs: `connect/`, `engine/`, `shared/`, `sender/`,
`receiver/`, `protocol/`, `relay/`, `packages/ui/` and `tools/`. Those paths
keep their commit history. The organisation edition (accounts, backend,
directory) stays private.

Why: the existing repository mixes the two products, and Connect lives on a
side branch. A Connect-only repository has one product, one README and one
default branch, and its history still shows how the code was built.

To do in Phase 1: scan the filtered history for secrets (gitleaks) before
publishing. Known in the history: throwaway test identities in the Android
interop vectors and a local-only development database password. Neither
grants access to anything, but both should be labelled or removed so scanners
and readers don't mistake them for leaks.

### D2. License: Apache-2.0 (2026-11-10)

Why: permissive, compatible with the bundled OpenSSL 3 (also Apache-2.0), and
it includes an explicit patent grant. Needs `LICENSE`, a `NOTICE` file, and
the third-party licenses of what's bundled in the apps (OpenSSL, Electron and
npm dependencies, CameraX, ZXing).

### D3. Hosting: free plan now, paid before a big launch (2026-11-10)

The mailbox and relay stay on Render's free plan for the first release and
the first small launch (r/SideProject). Before Show HN or wider promotion
they move to paid hosting (about $7-14 a month): a mailbox with a disk using
its SQLite storage (`MAILBOX_DB`), and the relay on a paid plan or a VPS.

Why: early traffic is small, and the free plan's limits (sleeps after 15
minutes idle, about a minute to wake; limited bandwidth; the in-memory
mailbox loses queued messages on restart) are acceptable if they're stated
plainly. A large launch would hit all of them at once.

Until the upgrade, the README lists these limits under known limitations.

### D4. Windows installer: unsigned for now (2026-11-10)

The Windows installer ships without a code-signing certificate. Windows
SmartScreen will show "Windows protected your PC" until enough people have
installed it. The install instructions explain that prompt honestly
("More info > Run anyway" for a file whose checksum and build attestation
you've verified). They never suggest turning off SmartScreen or antivirus.

Why: signing costs money and identity verification. Checksums and build
attestations (D5) still let anyone confirm the installer came from this
repository's source. Revisit once there are regular users: Azure Trusted
Signing or an open-source code-signing certificate.

### D5. Release builds in CI, Android key as a GitHub secret (2026-11-10)

Pushing a version tag (`v*`) builds all three apps on GitHub Actions from that
tag's source: the Android APK, the Windows installer and the Linux AppImage.
The workflow signs the APK with the release key stored as an encrypted GitHub
secret, writes `SHA256SUMS`, adds GitHub artifact attestations for every
file, and creates a draft release with notes.

Why: it's the strongest link between the public source code and the files
people download. Anyone can check that a file was built by this repository's
workflow from a specific commit.

Replaces: the earlier choice to keep secrets out of CI. The release key is
the only secret. A local, offline backup of it stays the source of truth:
without it, no update can be installed over an APK that has already been
shared.

### D6. The whole repository is open source, both products (2026-11-10)

Replaces D1. The existing repository, `Aditya-Karn234/PeerPayload`, was made
public with its full history: PeerPayload Connect and PeerPayload Enterprise
together. There is no separate Connect repository and no history filtering.

Why: the aim is to open-source the project completely, not only Connect.

Checked when it went public: a scan of the full history found no real
credentials. Every match was test data (throwaway keys and tokens in test
vectors and tests) or the local-only development database password in
`backend/.env.example` and `docker-compose.yml`. The live services don't
depend on any secret in the code: the Enterprise relay secret is generated by
Render and kept in its settings, Enterprise sessions are random tokens stored
in the database, and the Connect relay has no shared secret (it accepts only
tickets signed by a device's own key).

### D7. Apache-2.0 for the whole repository, added at once (2026-11-10)

Extends D2 from Connect to everything, Enterprise included. `LICENSE` and
`NOTICE` were added to `main` and `connect-foundation` on the day the
repository was found public without a license, since until then nobody could
legally reuse the code. Per-package `license` fields and full third-party
notices follow in Phase 1.

### D8. One `main` branch with both products (2026-11-10)

`connect-foundation` is merged into `main` in Phase 1, so the default branch
has both products and one README covers both. Render's Connect mailbox and
relay switch to deploy from `main`, and `connect-foundation` is retired.

Why: visitors land on `main`, which until now held only Enterprise.
`connect-foundation` already contains everything Enterprise has (as
equivalent commits), so merging it loses nothing. All tests run before the
merge is pushed.

Done 2026-11-10. Found while merging: Enterprise's backend and relay on
Render set `rootDir`, but now depend on `protocol/` outside it, and Render
makes nothing outside a service's `rootDir` available. Both now build and
start from the repository root (`cd backend && ...`), as Connect's services
already did. Checked with a fresh clone running the same commands.

Render now runs two Blueprints, both from `main`: `PeerPayload` (root
`render.yaml`: Enterprise backend, relay, database) and
`PeerPayload-connect` (`connect/render.yaml`: Connect mailbox, relay).
`connect-foundation` was deleted once both pointed at `main`.

### D9. GitHub's own security features, not separate tools (2026-11-10)

Turned on in the repository settings: private vulnerability reporting
(where `SECURITY.md` sends reports), Dependabot alerts and grouped
security updates, secret scanning with push protection, and CodeQL code
scanning. CodeQL runs from `.github/workflows/codeql.yml` rather than
GitHub's default setup, which couldn't build the Android app (it looks
for build files only at the repository root). Dependabot version updates
stay off: security updates only, to keep the noise down.

Why: they cover what Phase 1 planned to add separately (a secret scanner,
a code scanner, dependency audits) and run on every push without
maintenance.

### D10. Remove the legacy `frontend/` (2026-11-10)

The old web dashboard from before accounts existed. It didn't work with
the current backend and nothing used it, but its outdated dependencies
produced Dependabot alerts and pull requests. Deleted, along with its
Docker Compose service. It remains in the git history.

### D11. Fixing the first security findings (2026-11-10)

The first scans found 156 Dependabot alerts and 12 CodeQL alerts. In
order of risk:

1. **Enterprise backend, live and public.** Patched within the same major
   versions: proxy-addr (critical), body-parser, engine.io, qs. Added a
   per-IP rate limit to every API route. Fixed a log call that used the
   request URL as a format string. Done.
   CodeQL kept six "missing rate limiting" alerts on routes inside the
   router files. Dismissed as false positives: the limiter is app-wide and
   runs before every router, but CodeQL can't trace it through
   `lib/router.js`'s `createRouter` wrapper. Checked on the live server: a
   flagged route (`POST /auth/login`) answers with RateLimit headers.
2. **Connect: quadratic-time regex** on mailbox URLs, which arrive in other
   people's pairing links (100,000 slashes froze the app for 16 s).
   Replaced with a loop. Done; it reaches users with the next desktop
   release.
3. **`frontend/`:** removed (D10).
4. **Electron 33 in both desktop apps**, out of support: most of the
   remaining alerts. Upgrade both apps together with the build tools
   (vite, electron-builder), then release Connect desktop 0.2.6 and
   Enterprise 1.2.1. Dependabot's grouped pull request jumps straight to
   Electron 42 and vite 8 untested, so it is replaced by this work rather
   than merged. Upgraded to Electron 45.2.3 (the newest supported major),
   electron-vite 6, vite 8, @vitejs/plugin-react 6, electron-builder
   26.18; js-yaml 4.3.2 in electron-updater, which ships in Enterprise.
   Connect's two-window UI test passes on it. Released only after a manual
   check of both installers.

Accepted, not fixed: **deepmerge-ts** (stack exhaustion on recursive
objects) inside Prisma's command-line tool. The fix exists only in Prisma
8, two major versions up. The tool only merges the project's own
configuration while running database migrations at deploy, so no outside
input reaches it. Dismissed on GitHub as "vulnerable code not used";
revisit with the next Prisma major upgrade.
Update 2026-11-17: fixed after all by PR #7 (an automated suggestion,
merged after testing): an `overrides` entry in `backend/package.json` puts
deepmerge-ts 8.0.0 under Prisma 6; `prisma validate` and `generate` work
with it. Drop the override on the next Prisma major upgrade.

Also accepted: **minimatch** inside electron-builder's dependencies
(moderate, glob-pattern denial of service). Only fixable by moving
electron-builder to another major version, and it only reads the glob
patterns in our own build configuration, at build time.

### D12. Android transfers keep running in the background (2026-11-10)

Reported from use: switching to another app during a transfer on the phone
stopped it, because Android cuts a backgrounded app's network. The app now
runs a foreground service (type `dataSync`) while a transfer moves bytes or
an offer it sent waits for an answer, with a progress notification and a
Pause button. It holds a partial wake lock only while bytes move. Android 15
limits this service type to 6 hours a day; transfers are far shorter.

### D13. Offer notifications: an opt-in "Stay ready to receive", not push (2026-11-10)

Asked for: a notification when a paired device wants to send files. Offers
wait 10 minutes for an answer, so periodic checks (at most every 15 minutes
on Android) would miss them. The two real options:

- **Chosen:** an opt-in switch that keeps the mailbox connection alive in a
  foreground service (type `specialUse`), so offers arrive at once as
  notifications with Accept and Decline. Costs a permanent small
  notification and some battery; asks for a battery-optimisation exemption.
- **Not chosen:** push notifications through Firebase. Better for battery,
  but needs Google Play services and a Firebase project with Google
  credentials on the mailbox, lets Google see when a device gets messages,
  and rules out F-Droid. It also goes against why the QR scanner moved off
  Play services.

Off by default. With it off, offers still notify while the app is running.
Google Play (Phase 5) will ask for a justification of the `specialUse`
service; it's declared in the manifest.

Found on the way: on Android 12+, `allowBackup="false"` no longer stops
device-to-device transfer, which could copy the device's private keys to a
new phone. Added `dataExtractionRules` excluding everything.

### D14. Released after device testing: Connect 0.2.6 and Android 0.1.4, Enterprise 1.2.1 (2026-11-11)

Tested by hand on the owner's PC and a Galaxy A14 (Android 15) before
release:

- **Android 0.1.4:** a 300 MB transfer kept going with the app in the
  background and the screen locked; offer notifications arrived at once
  with the app swiped away; "Stay ready to receive" came back by itself
  after a reboot; pause and resume in both directions.
- **Connect desktop 0.2.6 (Electron 45):** transfers both ways with the
  phone, pause and resume from either side.
- **Enterprise 1.2.1 (Electron 45):** sign-in, a transfer between two
  accounts (desktop and CLI), one running copy only, changing a password.

Bugs the testing found, all fixed before release, each with a test where
one could be automated:

- A pause that reached the other side after its retries had given up
  left that side "failed"; it now becomes "paused".
- A sender answered a resume request with "removed" while it was
  resuming itself or still retrying, which ended the receiver's copy.
  Pressing Resume on both sides at once could end a transfer this way.
- Pausing between retry attempts didn't stop the retries.
- Enterprise allowed two running copies, which shared one sign-in and
  silently acted as each other's account.
- The Electron 45 build config built only the UI, so installers carried
  stale main-process code. Caught before release; installers are now
  checked inside after building.
- Enterprise had no way to change a password. Added: in Settings, with
  `peerpayload passwd`, and through the API; it signs out the account's
  other devices.

### D15. GitHub releases are for Connect only (2026-11-11)

The release workflow builds and publishes PeerPayload Connect: the Android
APK, the Windows installer and the Linux AppImage. Enterprise stays
distributed by hand to the organisation using it.

Why: Connect is the public product, usable by anyone with no account.
Enterprise installers are tied to one organisation's backend, so public
downloads of them would only work for people with an account there.

### D16. The Linux AppImage is tested on WSL (2026-11-11)

The first Linux build gets tried on this Windows 11 PC through WSL, whose
WSLg runs Linux desktop apps, including transfers to the Windows app and
the phone. Until that passes it isn't released.

### D17. The release key goes into GitHub secrets as planned (2026-11-11)

Confirms D5 now that the release workflow is next: the keystore and its
passwords become encrypted repository secrets, added by the owner (they
never pass through anyone else). The encrypted offline backup remains the
master copy.

### D18. Licence notices ship inside every app (2026-11-11)

Apache-2.0, MIT and the other licences of what the apps include require
their notices to travel with them. `tools/third-party-notices.js` builds
`legal/THIRD_PARTY_NOTICES.md` from what actually ships: the npm packages
installed for each desktop app (not the lockfile's builds for other
systems), the Android release's resolved libraries with licences from their
own POM files, OpenSSL in the engine, and Electron and Chromium (which ship
their own licence files). MIT packages without a licence file get the MIT
text with their author's copyright line. LICENSE, NOTICE and the notices
file go into both desktop installers (`resources/legal`) and the APK's
assets, where Device › Open-source licences shows them.

Found on the way, both fixed in Android 0.1.5: BouncyCastle 1.80 had three
advisories (Dependabot can't see Gradle dependencies, so the APK's 117
libraries were checked against OSV directly); BouncyCastle 1.86's jars each
carry the same licence file, kept once.

### D19. Linux AppImage works; releases build it on Ubuntu 22.04 (2026-11-11)

Built and tested as D16 planned, on Ubuntu 26.04 in WSL: the AppImage
(Electron 45, 155 MB) set up a device, paired, and sent and received files
with the Android app and the Windows app, direct.

- The engine links OpenSSL 3.5.9 built from source (`engine/build-linux.sh`)
  and needs only glibc. Ubuntu's static libcrypto wasn't used: it pulls in
  zlib and jitterentropy.
- Built on 26.04 the binaries need glibc 2.38, which excludes Ubuntu 22.04
  and Debian 12, so the release workflow builds on Ubuntu 22.04
  (glibc 2.35).
- WSLg quirks found while testing (documented in docs/CONNECT.md, not app
  bugs): a window that opens maximized isn't drawn; Windows' display
  scaling isn't passed on; new TLS connections inside WSL take seconds.

### D20. One version for Connect on every platform, from 0.3.0 (2026-11-11)

Connect's desktop app was at 0.2.6 and the Android app at 0.1.5. From the
first public release they share one version, starting at 0.3.0, and
releases are tagged `connect-vX.Y.Z` (the prefix keeps Enterprise's own
versions apart). The release workflow refuses a tag that doesn't match
both apps' versions.

Why: a release is one thing to the people downloading it; two numbering
schemes would make "which version do I have?" confusing.

### D21. Releases are drafts until published by hand (2026-11-11)

Pushing a `connect-v*` tag builds the APK, the Windows installer and the
AppImage on GitHub (Ubuntu 22.04 for Android and Linux), signs the APK,
checks the signing certificate, writes `SHA256SUMS.txt`, adds a build
attestation for each file and creates a **draft** release. Nothing is
public until the draft has been tried and published by hand. Steps in
docs/RELEASING.md.

### D22. First public release: PeerPayload Connect 0.3.0 (2026-11-11)

Published on GitHub Releases as the latest release (not a pre-release, so
`releases/latest` links work), with the Android APK, the Windows installer,
the Linux AppImage, `SHA256SUMS.txt` and a build attestation for each.
Release notes say what Connect is, what works, the known limits of an
early preview, and how to check a download.

Getting there took three drafts, none published:

1. Built before the fix for leftover `.incoming` folders: rebuilt to
   include it.
2. The Windows app couldn't start ("Cannot find module 'ws'"). The
   workflow never installed `client-core`'s dependencies; local builds had
   only worked because this machine had them from earlier. Fixed, and
   every release now smoke-tests each packaged desktop app (it must load
   its core code) before the draft is made.
3. Checked before publishing: checksums, attestations (built by
   `release.yml` from the tag), the APK's signing certificate, the
   AppImage's glibc floor (2.34), the smoke test on the downloaded files;
   then installed over the previous versions on Windows and Android, with
   transfers both ways.

### D23. Download history kept daily on a `stats` branch (2026-11-11)

GitHub shows only a running total per release file, so growth over time
(downloads this week, after a launch post) is invisible. A scheduled
workflow (`download-stats.yml`, daily at 00:30 UTC, on every published
release, and on demand) snapshots every release file's count and keeps:

- `downloads.csv`: date, release, file, platform, running total; one row
  per file per day.
- `summary.json`: total, last 7 and last 30 days and a daily series per
  platform (Android, Windows, Linux), for the landing page.
- `README.md`: the same as a table.

It lives on its own `stats` branch: daily commits would clutter `main`'s
history and start test runs (they're marked `[skip ci]` as well). No
third-party service is involved.

What the numbers are: downloads of release files, not users or installs.
One person can download several times, test and bot downloads count, and
nobody is identified. Re-uploading a file resets its GitHub count, so
recent-window figures never go below zero. Every place that shows the
numbers says "downloads".

### D24. A landing page on GitHub Pages, with no trackers (2026-11-11)

`site/index.html`, published by `.github/workflows/pages.yml` at
https://aditya-karn234.github.io/PeerPayload/. One static page: what
Connect is, how it works, downloads for each platform (the visitor's own
first), security and how to check a download, and the early-preview
limits. It uses the apps' design tokens and the SVG logo from `branding/`.

When it loads it asks GitHub for the latest release (so new releases need
no edit) and for `summary.json` from the `stats` branch, shown as
"N downloads so far ... not the number of users". No analytics, cookies or
external fonts; without JavaScript every button links to the releases page.

### D25. Listed on AlternativeTo; its badge is hosted here (2026-11-11)

PeerPayload Connect is listed at
https://alternativeto.net/software/peerpayload-connect/about/, linked as an
alternative to LocalSend, PairDrop, Warpinator, Blip and others, so people
looking for those can find it.

The README and the landing page show AlternativeTo's badge, but the image
is a copy in `site/` and the link has no `utm_` tags, instead of the
snippet AlternativeTo suggests (their image, tagged link). That snippet
would make every visitor's browser contact alternativeto.net, which would
break the landing page's no-trackers promise (D24). AlternativeTo says
self-hosting the badge is fine.

### D26. In the AppImage catalog; FUSE 2 note for Linux users (2026-11-14)

The AppImage project's discovery bot found the 0.3.0 AppImage and added it
to the AppImageHub catalog (AppImage/appimage.github.io PR #11986, merged
after their automated launch-and-screenshot test passed). Nothing was
submitted by hand. Its page, https://appimage.github.io/PeerPayload/,
went live on 2026-11-15 and is linked from the README and the landing page
as plain text (no third-party image, per D24).

Their test noted the AppImage uses the older runtime, which needs FUSE 2
(`libfuse2`), not installed by default on recent Ubuntu. Instead of
changing the build, the README and the release notes now say how to run
it anyway (install `libfuse2t64` / `libfuse2`, or
`--appimage-extract-and-run`). Their other remarks are left for later:
"linux" in the file name (cosmetic; renaming would change download links
and the stats) and no zsync update information (users re-download from the
release page).

### D27. More install channels: Obtainium, IzzyOnDroid, winget (2026-11-15)

To reach people through the tools they already use to install apps, without
changing how releases are built:

- **Obtainium** (Android): needs no submission; it installs and updates
  from this repository's GitHub releases. The README and the landing page
  link to it (badge copied into `site/`, as in D25). The link carries the setting
  "trim version string" `[0-9]+\.[0-9]+\.[0-9]+`: Obtainium reads the version
  from the tag (`connect-v0.3.0`) and otherwise always shows an update.
  Tested on a phone 2026-11-17.
- **IzzyOnDroid** (F-Droid-compatible repository): inclusion requested; it
  takes the APK from the GitHub releases. Store text, icon and screenshots
  are in `connect/android/fastlane/metadata/android/en-US/` (the layout
  F-Droid uses too). The APK no longer includes the Android build tools'
  "dependency metadata" block (`dependenciesInfo` off): it is encrypted for
  Google only, and F-Droid and IzzyOnDroid ask for it to be removed. This
  applies from the next release.
- **winget** (Windows): a manifest (`AdityaKarn.PeerPayloadConnect`,
  per-user NSIS installer) submitted to `microsoft/winget-pkgs`. New
  versions need a new manifest; automating that in the release workflow
  can come later.

F-Droid's main repository and Flathub need builds from source and are left
for later.

### D28. Enterprise is no longer hosted; Connect is the hosted product (2026-11-17)

Merging #7 made Render redeploy the Enterprise backend, which then failed
to start: `P1001: Can't reach database server`. The free Render Postgres
database had expired, so the earlier version could not run either. The code
was fine; Prisma loaded its configuration and schema normally.

Connect is the public product, so instead of paying for a database the
Enterprise services on Render (`orgxfer-backend`, `orgxfer-relay`) are
suspended and `orgxfer-db` is left to expire. The code, `render.yaml` and
the 1.2.1 apps stay in the repository; anyone can deploy their own backend.
Connect's mailbox and relay are separate services and are not affected
(Connect never used the Enterprise relay).


### D29. Runtime alerts fixed; build-time `tar` alerts dismissed (2026-12-05)

53 Dependabot alerts were open. #10 fixed the 17 that have an update:

- **`ws` before 8.23.0**: a peer can run the other side out of memory by
  flooding it with pings (CVE-2026-140009). This one mattered: Connect's
  relay and mailbox accept connections from anyone. `ws` is now 8.23.1 in
  every package. In `desktop/`, `engine.io-client` still pins `ws ~8.21`, so
  `package.json` has an `overrides` entry pointing it at the root `ws`.
- `engine.io` in `backend/` (socket.io 4.8.4), and `cross-spawn` 7.1.2 and
  `tar` 7.5.24 in both desktop apps.

The other 36 (`tar` before 8, `glob`, `minimatch`, in `desktop/` and
`connect/desktop/`) come from electron-builder. Even its latest version
(26.18) requires `tar ^7`. They only run on build machines, unpacking
Electron and Node downloads from trusted sources; the apps people install do
not contain them. Forcing `tar` 8 under electron-builder could break
installer builds, so they were dismissed on GitHub as "tolerable risk".
When electron-builder moves to `tar` 8, update it in both desktop apps.
