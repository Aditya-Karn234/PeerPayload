# PeerPayload

[![test](https://github.com/Aditya-Karn234/PeerPayload/actions/workflows/test.yml/badge.svg)](https://github.com/Aditya-Karn234/PeerPayload/actions/workflows/test.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

Send files straight from one device to another. The file's bytes go device
to device over TLS, directly when the devices can reach each other and
through a relay that only ever sees encrypted data when they can't.

Two products share one transfer engine:

| | PeerPayload Connect | PeerPayload Enterprise |
|---|---|---|
| For | Anyone: your own devices, friends, family | Teams in an organisation |
| Accounts | None. Each device makes its own key; you pair devices with a one-time link or QR code | Admin-created accounts, a directory of who's online, an audit log |
| Apps | Android, Windows, Linux | Windows desktop (Linux AppImage configured), CLI |
| Servers | A mailbox for small encrypted messages, and a relay | A backend with Postgres, and a relay |
| Status | Early preview: 0.3.1 on every platform | Released: 1.2.1 (no hosted server at the moment; deploy your own) |
| Guide | [docs/CONNECT.md](docs/CONNECT.md) | [docs/ENTERPRISE.md](docs/ENTERPRISE.md) |

## Downloads

**PeerPayload Connect: [website](https://aditya-karn234.github.io/PeerPayload/) · [latest release](https://github.com/Aditya-Karn234/PeerPayload/releases/latest)**
for Android (APK), Windows (installer) and Linux (AppImage). Every file is
built by GitHub from the tagged source, with checksums and a build
attestation; the release page shows how to check them. Enterprise is
distributed to the organisation using it, not here.

**Keep the app open on both devices** while you pair or send. Connect's
servers run on a free host that restarts when idle, so a pairing reply or
file offer waiting for a device that's closed can be lost. If nothing
arrives, open the app on both devices and send again.

On Linux: `chmod +x` the AppImage, then run it. If it doesn't start, install
FUSE 2 (`sudo apt install libfuse2t64` on Ubuntu 24.04+, `libfuse2` on
22.04) or run it with `--appimage-extract-and-run`.

On Windows you can also install it with [Scoop](https://scoop.sh), no admin
rights needed, and update it with `scoop update`:

```powershell
scoop bucket add peerpayload https://github.com/Aditya-Karn234/scoop-peerpayload
scoop install peerpayload/peerpayload-connect
```

On Android you can also install it with [Obtainium](https://obtainium.imranr.dev/),
which takes new versions straight from this repository's releases:

<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.peerpayload.connect%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FAditya-Karn234%2FPeerPayload%22%2C%22author%22%3A%22Aditya-Karn234%22%2C%22name%22%3A%22PeerPayload%20Connect%22%2C%22additionalSettings%22%3A%22%7B%5C%22fallbackToOlderReleases%5C%22%3A%20true%2C%20%5C%22versionExtractionRegEx%5C%22%3A%20%5C%22%5B0-9%5D%2B%5C%5C%5C%5C.%5B0-9%5D%2B%5C%5C%5C%5C.%5B0-9%5D%2B%5C%22%2C%20%5C%22matchGroupToUse%5C%22%3A%20%5C%22%5C%22%7D%22%7D"><img src="site/obtainium-badge.png" alt="Get it on Obtainium" width="160" height="62"></a>

Listed on [AppImageHub](https://appimage.github.io/PeerPayload/) and AlternativeTo:

<a href="https://alternativeto.net/software/peerpayload-connect/about/"><img src="site/alternativeto-badge-compact.svg" alt="PeerPayload Connect on AlternativeTo" width="183" height="62"></a>

## How it works

- **The engine** (`sender`, `receiver`, C++) moves the files: chunked,
  SHA-256 verified per chunk, resumable, pipelined, over TLS with the other
  side's certificate pinned. The apps run it as a program, or as a library
  on Android. See [docs/ENGINE.md](docs/ENGINE.md).
- **Connect** devices pin each other's keys (mutual TLS). A transfer tries
  a direct connection, then has the receiver dial out to the sender, then
  falls back to the relay. TLS runs end to end on all three.
- **Enterprise** apps sign in to a backend that handles accounts, presence
  and the audit log. The backend never sees file contents.

What is and isn't protected, and against whom, is written down in
[docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md).

## Building and testing

You need Node.js 22, CMake, a C++17 compiler and OpenSSL 3:

- **Windows:** MSYS2 MinGW64 at `C:\msys64` (or set `MINGW_BIN`), with
  `mingw-w64-x86_64-gcc`, `-cmake`, `-make` and `-openssl`.
- **Linux:** `sudo apt-get install cmake g++ libssl-dev`.

```sh
npm test               # builds the engine, then runs every test suite
npm run test:quick     # skip the build
node tools/test-all.js --only relay,connect-core
```

CI runs the same thing on Windows and Linux for every push. It doesn't
build the apps or installers yet, and the Enterprise backend has no
automated tests. Building each
app is covered in its guide: [Connect](docs/CONNECT.md) (desktop and
Android), [Enterprise](docs/ENTERPRISE.md) (backend, desktop, CLI).

## Project layout

```
sender/, receiver/    the two CLI binaries (C++): engine logic + thin main()
engine/                the engine as a library (static + .dll/.so) with a C API, for in-process use
shared/                protocol, TLS, hashing, and pipeline code shared by both
backend/               Express API + Prisma/Postgres + socket.io — auth, presence, directory, audit
client-core/           shared client logic (API calls, engine spawning) used by desktop/ and cli/
desktop/               Electron + React desktop app
cli/                   peerpayload command-line client
packages/ui/           shared presentational React components
relay/                 stateless WebSocket relay for transfers that can't connect directly
protocol/              every wire format defined once (tickets, tokens, cards, envelopes, Connect messages)
connect/core/          PeerPayload Connect client logic: identity, pairing, contacts, mailbox client, transfers
connect/mailbox/       Connect's store-and-forward service for encrypted messages between devices
connect/desktop/       Connect's Electron app
connect/android/       Connect's Android app (Kotlin + Compose) and the engine's Android/JNI build
render.yaml            Render Blueprint for Enterprise (backend + Postgres, relay)
connect/render.yaml    Render Blueprint for Connect (mailbox, relay)
docs/                  product guides, engine, security model, decisions
legal/                 third-party notices (generated by tools/third-party-notices.js)
branding/              the app icons as SVG (traced by tools/trace-logo.py)
site/                  the Connect landing page (GitHub Pages)
tools/                 test-all.js (npm test), benchmark harness, latency proxy, bench-log analysis
docker-compose.yml     local Postgres, and the backend in Docker
```

## Documentation

- [docs/CONNECT.md](docs/CONNECT.md): PeerPayload Connect, desktop and Android
- [docs/ENTERPRISE.md](docs/ENTERPRISE.md): PeerPayload Enterprise, backend, desktop and CLI
- [docs/ENGINE.md](docs/ENGINE.md): the transfer engine, its flags, performance, tests and diagnostics
- [docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md): what's encrypted, who can see what, known limits
- [docs/RELEASING.md](docs/RELEASING.md): how Connect releases are built, signed and published
- [docs/DECISIONS.md](docs/DECISIONS.md): decisions made while open-sourcing the project, and why

## Security

Please don't report vulnerabilities in public issues. See
[SECURITY.md](SECURITY.md) for how to report one privately.

## Contributing

Bug reports, testing on your own devices and pull requests are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
