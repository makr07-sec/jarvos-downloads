# JarvOS — downloads

Installers for **JarvOS** — a local-first desktop voice assistant.

Grab the latest build from the [**Releases**](../../releases/latest) page, or from
[jarvos.app](https://jarvos.app).

| Platform | File |
|---|---|
| Windows 10/11 (64-bit) | `-setup.exe` or `.msi` — not code-signed (see below) |
| macOS, Apple silicon (M1 or newer), preview | `.dmg` — signed and notarised |
| Linux x86-64, preview | `.AppImage` / `.deb` / `.rpm` |

**Windows says "Windows protected your PC"?** The Windows installer isn't code-signed, so
SmartScreen may stop it the first time. Click **More info**, then **Run anyway**.

**Check a download.** Every release lists the SHA-256 of each file in
[`SHA256SUMS`](../../releases/latest/download/SHA256SUMS). Compare it with
`Get-FileHash <file>` in PowerShell, or `shasum -a 256 <file>` on macOS and Linux.

This repository holds **only the published installers**. It carries no source
code: the application source lives in a private repository, and the binaries are
built there by CI and copied here so that downloads work without making the
source public.

Bugs and questions: <support@jarvos.app>
