<p align="center">
  <img src="screenshots/logo.png" width="96" alt="TimeTAR logo">
</p>

<h1 align="center">TimeTAR</h1>

<p align="center">
  <b>An archive that opens on the day you choose.</b><br>
  Time-locked archiver for Windows and Linux.
</p>

<p align="center">
  <a href="https://timetar.org"><b>timetar.org</b></a> ·
  <a href="https://github.com/t39k0x/TimeTAR/releases/latest">Download</a> ·
  <a href="https://timetar.org/changelog">Changelog</a> ·
  <a href="https://github.com/t39k0x/TimeTAR/issues">Report a problem</a>
</p>

<p align="center">
  <img src="screenshots/main.png" width="720" alt="TimeTAR main window">
</p>

TimeTAR packs your files into a `.ttar` archive and locks it until the date you pick.
Nobody can open it early: not you, not TimeTAR, not someone who changes the computer clock.
No sign-up, no accounts, 16 interface languages.

> **About this repository.** TimeTAR is free for personal use but it is not open source.
> This repository holds the README, the license, release builds and the issue tracker.
> The source code is not published here.

## What it is for

- **A letter to the future.** A message to yourself or your kids that opens on a birthday or ten years from now.
- **Delayed access.** Keys, passwords and documents that become available only after a given date.
- **Contests and surprises.** Answers, results and gifts that nobody can peek at in advance.
- **Digital detox.** Lock away a game or a social app until the weekend.

## Features

- **drand time lock.** The unlock date is checked against the public [drand](https://drand.love) randomness beacon (League of Entropy), not your computer clock. The key appears on the network at exactly the chosen minute.
- **Triggers.** An archive can open earlier than its date when a condition is met: a crypto price (about 100 top coins), a wallet balance or an incoming transfer (Bitcoin, Ethereum incl. USDT/USDC, TRON, TON). Conditions are checked and signed by the timetar.org oracle. Creating triggers needs TimeTAR Pro or Business; any version opens archives with triggers. [More about triggers](https://timetar.org/triggers)
- **Strong encryption.** zstd compression and XChaCha20-Poly1305 in 1 MiB chunks. Any tampering, reordering or truncation is detected.
- **Password on top.** Optional password stretched with Argon2id (64 MiB, 3 passes).
- **Two-factor protection.** The authenticator secret (Aegis, 2FAS, Bitwarden…) becomes part of the archive key.
- **Opens ZIP, RAR and 7z.** Browse and extract ZIP, RAR (versions 1.3 to 7, including solid and multi-volume `.part1.rar` / `.r00`), 7z, TAR, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst` and single `.gz`, `.bz2`, `.xz`, `.zst` files, including password-protected ones. Read-only: new archives are always time-locked `.ttar`.
- **Familiar interface.** A classic archiver window with a file list, toolbar, view, test, add, delete, search and a wizard. Light and dark themes.
- **Fits into Windows.** The installer associates `.ttar` files and adds “Add to archive” and “Extract here” to the Explorer menu.
- **Linux.** AppImage, `.deb` package and the `ttar` console tool.
- **16 languages.** Your own translation is a single JSON file.
- **Command-line tool.** `ttar` creates, inspects, extracts, tests and edits archives from scripts.

## Screenshots

| | |
|---|---|
| <img src="screenshots/add.png" alt="Creating an archive"><br>Creating an archive: date, password, 2FA, comment | <img src="screenshots/locked.png" alt="Locked archive"><br>A locked archive with a countdown |
| <img src="screenshots/totp.png" alt="2FA setup"><br>2FA setup with a QR code | <img src="screenshots/locked_dark.png" alt="Dark theme"><br>Dark theme |
| <img src="screenshots/trigger.png" alt="Crypto price trigger"><br>TimeTAR Pro: a trigger opens the archive early when Bitcoin reaches a price | <img src="screenshots/open.png" alt="Unlocked archive"><br>An unlocked archive |
| <img src="screenshots/wizard.png" alt="Wizard"><br>The wizard | |

<p align="center"><img src="screenshots/setup.png" width="560" alt="TimeTAR Setup"><br>TimeTAR Setup installer</p>

## Download

Get the latest version from [Releases](https://github.com/t39k0x/TimeTAR/releases/latest) or from [timetar.org](https://timetar.org/#download).

| File | Platform | What it is |
|---|---|---|
| `TimeTAR-Setup.exe` | Windows 10/11, 64-bit | Installer (recommended). No admin rights needed. |
| `TimeTAR.exe` | Windows 10/11, 64-bit | Portable program, no installation. |
| `ttar.exe` | Windows 10/11, 64-bit | Command-line tool. |
| `TimeTAR-x86_64.AppImage` | Linux x86-64, glibc 2.28+ | Runs without installation: `chmod +x`, then start it. |
| `timetar_amd64.deb` | Ubuntu, Debian, Mint | `sudo apt install ./timetar_amd64.deb` |
| `ttar` | Linux x86-64 | Command-line tool. |

Each release lists SHA-256 checksums. The Windows files are not code-signed yet, so SmartScreen may warn about them: click “More info”, then “Run anyway”, after checking the file with `Get-FileHash .\TimeTAR-Setup.exe` in PowerShell.

## How it works

1. **You pick a date.** TimeTAR computes which round of the drand quicknet network falls on that minute. Rounds happen every 3 seconds on a schedule known in advance.
2. **The key is locked in the future.** A random part of the key is encrypted with tlock to that round. Only the round signature can decrypt it, and nobody has that signature yet.
3. **The time comes.** The League of Entropy publishes the round signature, TimeTAR fetches it and opens the archive.

The archive key is derived with HKDF-SHA256 from the time lock, the password (if set) and the 2FA secret (if enabled). There is no backup “master key”, so nobody can bypass the lock.

## Command line

```
ttar create letter.ttar docs -u "2030-03-01 12:00" -p --2fa --comment "Open on my birthday"
ttar info letter.ttar
ttar extract letter.ttar -o out -p --2fa "XXXX XXXX ..."
ttar test letter.ttar
ttar list photos.rar          # other formats too: list, extract, test
ttar extract backup.7z -o out -p
```

Dates: `YYYY-MM-DD HH:MM`, `DD.MM.YYYY HH:MM`, RFC 3339 or relative: `+10m`, `+2h`, `+3d`, `+1y`.

## Questions and problems

- Bugs and ideas: [open an issue](https://github.com/t39k0x/TimeTAR/issues/new/choose).
- FAQ: [timetar.org](https://timetar.org/#faq).
- Licenses: [timetar.org/pricing](https://timetar.org/pricing); your keys and devices: [timetar.org/account](https://timetar.org/account).
- Anything else: support@timetar.org.

## Editions and license

| | Free | Pro | Business | Enterprise |
|---|---|---|---|---|
| Price | $0 | $19 one-time | $39 per seat / year | on request |
| Use | personal, non-commercial | personal | commercial | commercial, large teams |
| Time-locked archives, password, 2FA | ✓ | ✓ | ✓ | ✓ |
| Latest unlock date | 1 year ahead | no limit | no limit | no limit |
| Open any archive, incl. with triggers | ✓ | ✓ | ✓ | ✓ |
| Create triggers | | up to 30 active | 100 active per seat | 5× Business |
| Ads | strip in the program | none | none | none |
| Devices | any | 3 | 1 per seat + 1 | 1 per seat + 1 |

Buy a key at [timetar.org/pricing](https://timetar.org/pricing) with cryptocurrency; it is issued automatically once the payment is confirmed. Enter it in **Help → License** (or `ttar license activate <key>`).

TimeTAR is proprietary software, not open source. You may not modify, decompile, resell or redistribute the program, or share license keys. See [LICENSE.md](LICENSE.md).
