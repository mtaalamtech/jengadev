# JengaDev

**A portable, zero-config local dev server for Windows and Linux.** Caddy, PHP, MySQL/MariaDB, PostgreSQL, SQLite, and Mailpit, managed from one browser dashboard — with automatic local HTTPS out of the box.

[![Latest release](https://img.shields.io/github/v/release/mtaalamtech/jengadev?label=latest)](https://github.com/mtaalamtech/jengadev/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mtaalamtech/jengadev/total?label=downloads)](https://github.com/mtaalamtech/jengadev/releases)
![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform: Windows](https://img.shields.io/badge/platform-Windows-0078D6.svg)
![Platform: Linux](https://img.shields.io/badge/platform-Linux-FCC624.svg)

[![Download for Windows](https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=windows)](https://github.com/mtaalamtech/jengadev/releases/latest)
[![Get it for Linux](https://img.shields.io/badge/Get%20it-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#linux)

![JengaDev dashboard overview](docs/dashboard-overview.png)

## Why JengaDev

Everything a PHP project needs locally, free for any use, on Windows **and** Linux:

| | **JengaDev** | Laragon 7 | Laravel Herd (Windows) | XAMPP |
|---|---|---|---|---|
| Price | **Free for any use** | Free for non-commercial use; paid licence for commercial use | Free; databases and mail need Herd Pro (paid) | Free |
| Source | **Open source (MIT)** | Closed source | Closed source | Open source |
| Platforms | **Windows & Linux** | Windows | Windows & macOS | Windows, macOS & Linux |
| Local HTTPS | **Automatic for every site, certificate trusted for you** | One click per site; trust the certificate yourself | Per site | Manual setup |
| Mail catcher | **Mailpit built in** | Mailpit bundled | Herd Pro (paid) | Not bundled |
| PostgreSQL | **Built in** | Add-on | Herd Pro (paid) | Not bundled |
| Manage it from | **A browser dashboard, including on headless Linux servers** | Desktop app | Desktop app | Desktop control panel |

<sub>Based on each project's own website and documentation as of November 2026. If something here is out of date, please [open an issue](https://github.com/mtaalamtech/jengadev/issues) and we'll fix it.</sub>

## Features

- **Automatic local HTTPS** for every hosted site — Caddy issues each host a certificate from JengaDev's own local certificate authority, so `https://name.test` just works (plain `http://` keeps working too). On Windows, JengaDev trusts that authority for you the first time the web server starts (one Windows permission prompt); on Linux, run `./trust-ca.sh` once. No mkcert, no manual certificate setup.
- **Multiple databases** — MySQL/MariaDB, PostgreSQL, and SQLite, each with an admin UI (phpMyAdmin/Adminer).
- **Mailpit built in** — catch and inspect outgoing mail from every hosted site without touching a real SMTP server.
- **Per-host PHP error logs** with automatic size-based rotation, so logs stay manageable as the number of sites grows.
- **Switchable PHP versions** — switch between PHP 8.2 and 8.3 from the dashboard; the active version serves every site.
- **Start on launch** — tick the services you want on the Overview tab and JengaDev starts them by itself whenever it launches, including at Windows login.
- **Composer bundled** — available on PATH as `composer` right after install (Windows) or inside the PHP containers (Linux), so dependency installs work out of the box with no separate download.
- **Browser dashboard** — start/stop services, manage hosts, databases, and PHP config from `http://127.0.0.1:4000`, opened automatically (with an authenticated session) when you launch JengaDev.
- **Auto-updater** — checks GitHub Releases for new versions; you approve every update explicitly.

## Installation

### Windows

1. Download the latest `JengaDev_Setup_Full_*.exe` from [Releases](https://github.com/mtaalamtech/jengadev/releases).
2. Run it (it requests admin rights once, to install services and secure its own install folder).
3. JengaDev starts and opens its dashboard automatically.

**Installer blocked with "Error 4551: An Application Control policy has blocked this file" / "part of this app has been blocked"?**

That's Windows 11's **Smart App Control**, not a regular antivirus warning - it blocks Inno Setup's self-extracted temp helper because this installer isn't code-signed yet, and unlike normal SmartScreen there's no "Run anyway" button for it. To install anyway: **Windows Security → App & browser control → Smart App Control → turn it Off**, then re-run the installer. If that setting is greyed out, Smart App Control has already locked into enforcement on that machine and unsigned software can't be installed without a Windows reinstall.

### Linux

Docker-based — Caddy, PHP, MariaDB, PostgreSQL, Mailpit, Adminer, and phpMyAdmin run as containers (prebuilt images, nothing compiles locally), and the daemon itself is a single compiled binary with no other dependencies.

```bash
git clone https://github.com/mtaalamtech/jengadev.git
cd jengadev/linux
./install.sh
```

Requires only Docker (the script installs it for you on Debian/Ubuntu and Fedora/RHEL if it's missing) - no Node.js, no local builds. The dashboard is reachable at `http://127.0.0.1:4000` and, since Linux dev boxes are often headless servers rather than desktops, over the LAN too; `install.sh` prints both tokenized links when it finishes.

Composer is bundled in the PHP containers - run it against your project with, e.g., `docker compose exec php83 composer install`.

Every host is served at `https://<name>.localhost` with a certificate from Caddy's local certificate authority. To stop browser warnings, trust that authority once with `./trust-ca.sh` (adds it to the system store and to Chrome/Firefox's certificate databases; needs `libnss3-tools`/`nss-tools` for the browser part). On a headless dev server, use the dashboard's **SSL Tools → Download certificate** instead and import it on the machine your browser runs on.

## Security

JengaDev went through a structured security review before this repository went public — authentication on every dashboard API call, checksum-verified downloads for every third-party component it fetches, and a locked-down install directory so other accounts on a shared machine can't tamper with it.

Local HTTPS works by trusting a root certificate authority that is generated on your machine and never leaves it (`data\caddy\pki\` on Windows, the `caddy_data` Docker volume on Linux). Anyone who could read its private key could issue certificates your browser trusts, so treat that folder like any other credential. The Windows uninstaller removes the authority from the Windows trust store again. Found a security issue? Please open a private security advisory on this repo rather than a public issue.

## OS compatibility notes

A living list of OS-version-specific behavior that has actually broken JengaDev in the field, kept here so the next report fits a known pattern instead of starting from zero. Add to this whenever a bug turns out to be OS-version-specific rather than a JengaDev bug outright.

| OS / version | What changed | Affected | Status |
|---|---|---|---|
| Windows 11 24H2/25H2 (Aug 2026, KB5120998) | `wmic.exe` fully removed - can't even be re-added as a Feature on Demand (it became optional/not-installed-by-default back in 22H2, but this is when it actually disappeared for most machines) | Process CPU/memory stats (`pidusage` dependency) | Fixed in v1.0.38 - upgraded to `pidusage@4.1.0`, which detects wmic's absence and falls back to a PowerShell-based method instead of crashing |
| Windows 11 (fresh/clean installs) | **Smart App Control** blocks unsigned executables with no user override, including Inno Setup's self-extracted temp installer helper | Installation itself (Error 4551) | Documented workaround (disable Smart App Control) in the Windows install section above; the durable fix is code signing, deferred for now as a cost decision |

When a bug report says "only on Windows 11" / "only on this one machine" / "worked before a Windows update": check the Windows release health dashboard (`https://learn.microsoft.com/en-us/windows/release-health/`) for what changed in that build, and check whether any bundled or `npm`-installed dependency shells out to a command-line tool that might be affected (`grep -rn` for the tool name across `daemon/`, `JengaDevTray.cs`, and `node_modules/` is usually enough to confirm or rule it out, same as the `pidusage`/`wmic` case above).

## Third-party components

On Windows, JengaDev bundles or downloads Caddy, PHP, Composer, MariaDB, PostgreSQL, phpMyAdmin, Adminer, Mailpit, and Node.js, each under its own license, plus a set of permissively-licensed npm packages. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) for the full list. On Linux, those same components run as official upstream Docker images instead of bundled binaries - see each image's own listing on Docker Hub/GHCR for its license.

## License

JengaDev's own source code (`daemon/`/`dashboard/` for Windows, `linux/daemon/`/`linux/dashboard/` for Linux) is licensed under the [MIT License](LICENSE). Bundled or containerized third-party components keep their own licenses.

---

Built by [Core Mtaalam Technologies](https://mtaalamtech.com).
