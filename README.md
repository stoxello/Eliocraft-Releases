# Eliocraft Classic (MonoGame)

Eliocraft Classic runs on MonoGame. The launcher and game downloads in
this repository are for **Eliocraft Classic**. The new edition of Eliocraft
is being developed in Unity.

Eliocraft Classic is no longer available from the Microsoft Store. You can
still install it with the Windows launcher from GitHub.

## Quick start

1. Open [GitHub Releases](https://github.com/stoxello/Eliocraft-Releases/releases)
   and find the latest release tagged `launcher-v` followed by a version number.
2. Under **Assets**, download `Eliocraft-Launcher-<version>-win-x64.zip`.
3. Extract the ZIP and run `Eliocraft.Launcher.exe`. The launcher downloads
   the latest compatible client and starts Eliocraft Classic.

Or download a specific **client** ZIP directly and run `Eliocraft.exe`.

## What you get

- **Client** — the self-contained Windows x64 game, published per version as
  `Eliocraft-<version>-win-x64.zip` plus a `.sha256` checksum.
- **Launcher** — the stable entry point that downloads and installs the correct
  client for your network protocol line. Published as
  `Eliocraft-Launcher-<version>-win-x64.zip` plus a `.sha256` checksum.
- **`client-versions.json`** — the catalog mapping each network protocol line to
  the newest compatible client patch release.

## System requirements

- **Windows x64**. Client and launcher releases are self-contained; no .NET
  runtime is required.
- A GPU capable of OpenGL 3.0+ (MonoGame/DesktopGL).

## The launcher

The launcher is the stable entry point for versioned clients:

- Files live under `%LOCALAPPDATA%\Eliocraft`:
  `versions\<version>\` for extracted clients, `launcher-cache\` for cached
  catalog data and downloads.
- It supports direct connection with handoff arguments, e.g.:
  `Eliocraft.Launcher.exe --protocol 1.8 --connect play.example.com:25599`
  (`--version` is an alias for `--protocol`; `--manifest` accepts an HTTPS or
  `file:` catalog URL).
- When a client is incompatible with a selected server, the launcher starts the
  correct version and the game hands back to it automatically.

## Verifying downloads

Each release asset has a companion `*.sha256` file. Verify with PowerShell:

```powershell
Get-FileHash .\Eliocraft-1.x.x-win-x64.zip -Algorithm SHA256
```

or on Linux/macOS:

```bash
sha256sum Eliocraft-1.x.x-win-x64.zip
```

## Versioning

- Client releases use `client-vX.Y.Z` tags. The tag must match the compiled game
  version. Protocol-breaking changes bump the minor (channel) number; patches
  stay within a channel. Do not replace an existing client asset — publish a new
  patch tag and update the catalog entry instead.
- Launcher releases use independent `launcher-vX.Y.Z` tags.
- The game server is distributed separately in
  [Eliocraft Server](https://github.com/stoxello/Eliocraft-Server).
