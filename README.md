# I Ching Oracle

A free, browser-based oracle for the **I Ching** (易經, *Yijing*) — the ancient Chinese *Book of Changes*. Ask a sincere question, cast one of the 64 hexagrams, and read its traditional counsel.

**Live app:** <https://radius.center/iching/>

Current version: **1.5.0** — see [Version history](#version-history) and the [version badge on the help page](https://radius.center/iching/help.html).

## What this is

The I Ching Oracle is a tool for reflection. You ask a sincere question, the app casts one of the 64 hexagrams of the *Book of Changes*, and you read its traditional counsel. It does not predict the future or make decisions for you — it offers an ancient perspective to think with, and the choice stays yours.

## How to use it

1. **Ask one real question.** Type it into the box on the main page. Open questions work best — *"How should I approach this move?"*, *"What should I understand about this relationship?"* — though a plain *"Should I…?"* is fine too. One question per cast.
2. **Cast the hexagram.** Tap **Submit**. The app draws one of the 64 hexagrams at random — the traditional act of casting, with no answer favored over another.
3. **Read the judgment first.** The short italic passage is the classical answer to your question. The explanation beneath it describes the situation the hexagram pictures and the attitude it asks of you.
4. **Reflect — and don't repeat yourself.** Sit with the reading before casting again. The traditional etiquette is not to re-ask the same question hoping for a better answer. Use **Reset** to clear the page for a new question.

> Your question is free text and stays in your browser — the cast itself is unaffected by what you type. Think of the question as a way of focusing your own attention on what you really want to know.

## Reading your result

Every reading has the same four parts:

- **The hexagram image.** Six lines stacked from bottom to top. A solid line is *yang*; a broken line is *yin*. The bottom line is the first.
- **The number and name.** E.g. "Hexagram 11 · 泰 · Peace" — its place in the classic King Wen sequence, the Chinese name, the pinyin reading and the usual English title.
- **The judgment.** The brief classical answer to your question — the core of the reading.
- **The explanation.** The commentary: the image behind the hexagram, the situation it describes and the counsel that follows from it.

```
▬▬▬▬▬▬▬▬▬   ← sixth (top)
▬▬▬   ▬▬▬
▬▬▬▬▬▬▬▬▬
▬▬▬   ▬▬▬
▬▬▬▬▬▬▬▬▬
▬▬▬   ▬▬▬   ← first (bottom)
```

Solid = yang, broken = yin. Counted from the bottom line upward, the lines form a six-bit pattern — the hexagram above reads `1 0 1 0 1 0`.

## Features

- **All 64 hexagrams**, each with its King Wen number, Chinese name, pinyin, English title, judgment and explanation.
- **One-tap casting** — the traditional random draw, no favorites.
- **Dark and light themes**, remembered between visits via `localStorage`.
- **Mobile-friendly** — enlarged toggle, help button and action buttons on small screens.
- **Help & Guide page** (`help.html`) with a searchable reference to every hexagram by number, name or pinyin.
- **No dependencies, no build step** — plain HTML, CSS and JavaScript.
- **Android app** — `iching.apk` packages the live site as a Trusted Web Activity (see [Android app](#android-app)).
- **Desktop apps** — native offline builds with Tauri 2 for Windows, Linux and macOS, x64 and ARM64 (see [Desktop app](#desktop-app)).
- **Self-host installer** — `INSTALL.sh` (macOS/Linux) and `INSTALL.ps1` (Windows) fetch the latest version from GitHub into a local web server.

## Quick start

Open `iching.html` (or `index.html`, which redirects to it) in any modern browser. No server is required.

If you prefer to serve it locally:

```sh
python -m http.server 8000
# then visit http://localhost:8000/iching.html
```

## Install it on your own web server

The I Ching Oracle is static HTML and JavaScript: it needs **no Node.js, PHP, or database** — only **Git** (to fetch the app from GitHub) and a **web server** (Apache, Nginx, or IIS on Windows).

Two installers are included because Windows and Unix systems do not share a built-in scripting runtime — there is no single script that runs out of the box on all three:

| OS | Script | Run it with |
| --- | --- | --- |
| Windows | `INSTALL.ps1` | PowerShell (as Administrator, so IIS and `C:\inetpub` can be written): `powershell -ExecutionPolicy Bypass -File .\INSTALL.ps1` |
| macOS | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `bash INSTALL.sh`) |
| Linux | `INSTALL.sh` | Terminal: `./INSTALL.sh` (or `sudo bash INSTALL.sh`) |

Each script:

1. Detects the operating system and package manager (apt, dnf, yum, pacman, zypper, Homebrew, winget/Chocolatey, IIS on Windows).
2. Checks the pre-requirements — Git and a web server (Apache or Nginx on macOS/Linux, IIS on Windows).
3. If something is missing, explains that it is needed and asks before installing the latest stable version. If it is already installed, checks whether a newer stable version is available and asks whether you would like to upgrade — the upgrade is optional.
4. Clones the latest version of the app from `https://github.com/bumpper/I-Ching.git` and copies it into the web server's document root in a folder named `iching`, e.g. `/var/www/html/iching`, `/Library/WebServer/Documents/iching`, or `C:\inetpub\wwwroot\iching`.
5. Prints the installed version, folder, URL (`http://localhost/iching/`), help page and Android APK link when finished.

Options: `--yes` / `-Yes` accept the prompts non-interactively, `--dry-run` / `-DryRun` show what would happen without changing anything, and `--webroot DIR` / `-WebRoot DIR` override the detected document root. `INSTALL.sh` also accepts `--server apache|nginx`.

## Android app

`iching.apk` is the I Ching Oracle web app wrapped as an Android Trusted Web Activity, pointing at `https://radius.center/iching/`. It opens full-screen without browser controls and always shows the live site, so web updates appear in the installed app automatically. The APK's `versionName` mirrors the web app's version (`VERSION`) and its `versionCode` is `major*10000 + minor*100 + patch`.

- Download or sideload: `https://radius.center/iching/iching.apk` — copy it to the phone and tap it, or `adb install iching.apk`.
- Package: `center.radius.iching`; signing certificate SHA-256 is verified through `https://radius.center/.well-known/assetlinks.json`.
- Rebuilt on every release: bump `VERSION`, update the version badge and README, then run the Android build (`iching-android/build-apk.sh` inside this folder on the maintainer's PC), which regenerates the APK as `iching.apk` and copies it into the app folder. `iching-android/` is excluded from the public repository by `.gitignore` (it holds the signing keystore) and is not deployed.
- **iOS wrapper project** — `iching-ios/` is a WKWebView shell with an Xcode project (`IChing.xcodeproj`, bundle id `center.radius.iching`) that loads the live app. It is excluded from the public repository by `.gitignore`; on macOS run `./iching-ios/build-ipa.sh` to build `iching.ipa` into this folder. No `.ipa` exists yet — it cannot be built on Windows. On iPhone and iPad the site also works from Safari and can be added to the home screen ("Add to Home Screen") using `manifest.json` and `icons/`.

## Desktop app

Native offline builds of the I Ching Oracle using **Tauri 2** (2.13.1). The web app is copied into `tauri/src/` and embedded in the executable, so the desktop builds need no browser and no internet connection. The Tauri project lives in `tauri/`; see [`tauri/README.md`](tauri/README.md) for the build recipe (Windows, Linux via the VPS Docker container, macOS on a Mac, each for x64 and ARM64).

The built files sit next to `iching.html` in this folder:

| OS | Architecture | Files |
| --- | --- | --- |
| Windows | x64 | `iching.exe` — standalone executable, no installer |
| Windows | ARM64 | `iching-arm64.exe` — standalone executable, no installer |
| Linux | x64 | `iching` (binary), `iching.deb`, `iching.rpm` |
| Linux | ARM64 | `iching-arm64` (binary), `iching-arm64.deb`, `iching-arm64.rpm` |
| macOS | Apple Silicon | `iching-arm64.dmg` (built on a Mac) |
| macOS | Intel | `iching.dmg` (built on a Mac) |

- ARM64 deliverables always carry the `-arm64` suffix.
- The version displayed in the app (on the help page) and stored in the packages is synced from `VERSION` by `tauri/scripts/sync-web.sh`.
- The desktop builds are refreshed on every app update, together with the APK and IPA, so they stay in step with `VERSION`.
- The macOS builds are produced on macOS only (Tauri needs the Xcode SDK); until they are built on a Mac there are no `.dmg` files in the folder, and on macOS the web app can still be used from Safari.

## Version history

Versioning is semantic (`MAJOR.MINOR.PATCH`): new features bump the minor version, fixes and housekeeping bump the patch version. `VERSION` is the source of truth. On every update, the same number must be updated in all of these places:

1. `VERSION`
2. The **Current version** line at the top of this README (`Current version: **X.Y.Z**`) and a new row in the [Version history](#version-history) table
3. The version badge at the top of `help.html` and the `app-version` meta tags in `iching.html` and `help.html`
4. The Android `versionName` (via `iching-android/build-apk.sh`, which reads `VERSION`) and iOS `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` in `iching-ios/`
5. The Tauri desktop project — `tauri/scripts/sync-web.sh` copies the web app into `tauri/src/` and writes `VERSION` into `package.json`, `package-lock.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` and `src-tauri/Cargo.lock`; then rebuild the desktop packages (`iching.exe`, `iching-arm64.exe`, the Linux binaries/deb/rpm and, on a Mac, the `.dmg` files)

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | 2025-10-03 | Initial release: all 64 hexagrams with Wilhelm/Baynes judgments and explanations, question box, random cast, dark/light toggle |
| 1.1.0 | 2026-11-20 | Interface refresh; theme switch and form controls restyled |
| 1.2.0 | 2026-12-06 | Mobile layout: enlarged dark/light switch, help button, hexagram images and Submit/Reset buttons; UI refinements |
| 1.3.0 | 2026-12-07 | New light theme; app moved to `iching.html` with `index.html` redirect; `help.html` rebuilt with guide and searchable 64-hexagram reference |
| 1.3.1 | 2026-12-07 | README added; SEO metadata, structured data, and GitHub repo description/topics |
| 1.4.0 | 2026-12-23 | Version tracking (`VERSION`); Android APK (`iching.apk`) and self-host installers (`INSTALL.sh`, `INSTALL.ps1`); web manifest and icons; help page shows the version |
| 1.5.0 | 2026-12-25 | Tauri desktop apps updated to Tauri 2.13.1 with the current web app embedded; standalone Windows exe (x64 + ARM64), Linux binary/deb/rpm (x64 + ARM64), macOS build instructions; desktop builds versioned from `VERSION` |

Earlier versions are reconstructed from the repository history before versioning was introduced; 1.4.0 is the first release with an explicit `VERSION` file.

## Background

The I Ching or *Yijing* (Chinese: 易經), usually translated *Book of Changes* or *Classic of Changes*, is an ancient Chinese divination text and among the oldest of the Chinese classics. As a divination text, it is used for a Chinese form of cleromancy.

Each of the 64 possible sets corresponds to a hexagram, which can be looked up in the I Ching. The hexagrams are arranged in an order known as the King Wen sequence. *Hexa* in hexagram means six, which refers to the six lines that form a hexagram. Each line can be solid (yang / male) or broken (yin / female), so there are 2⁶ = 64 possible combinations. Each hexagram has its own particular meaning in divination, and so do its lines. They represent yin and yang, the basic polarities of Chinese cosmology and philosophy.

The hexagrams have their own symbolic meanings, but these stem from the two trigrams of which each consists. A trigram is a combination of three lines that can either be whole or broken in two, giving eight possible trigrams (2 × 2 × 2). Each trigram represents a basic natural force, and the meaning of a hexagram is decided by which two trigrams are paired in it, one above the other.

### A little history

The book grew out of divination practices of the Zhou dynasty, roughly three thousand years ago. Tradition credits King Wen with arranging the hexagrams in the sequence we still use and the Duke of Zhou with the short line texts; later Confucian scholars added the commentaries known as the *Ten Wings*. What began as a manual for reading cracked oracle bones and stalks gradually became a book of wisdom studied for its philosophy as much as for its divination.

### About the readings

The judgments and explanations follow the classic Richard Wilhelm translation, rendered into English by Cary F. Baynes — the version that has served as the standard Western I Ching for generations. The text is reproduced as an aid to reflection; treat it as counsel to weigh, not a verdict.

## Files

| File | Purpose |
| --- | --- |
| `iching.html` | The oracle application |
| `index.html` | Redirect to `iching.html` |
| `help.html` | Help & guide plus the searchable 64-hexagram reference and the version badge at the top |
| `VERSION` | Current app version (semantic `MAJOR.MINOR.PATCH`), read by the release process and Android build |
| `manifest.json`, `icons/` | Web app manifest and Android/PWA icons (192, 512, maskable 512) |
| `iching.apk` | Android Trusted Web Activity package of the live app |
| `iching.exe`, `iching-arm64.exe` | Windows desktop builds (x64, ARM64) — standalone executables |
| `iching`, `iching.deb`, `iching.rpm` | Linux x64 desktop build: binary, Debian/Ubuntu and Fedora/RHEL packages |
| `iching-arm64`, `iching-arm64.deb`, `iching-arm64.rpm` | Linux ARM64 desktop build |
| `tauri/` | Tauri 2 desktop project (see [`tauri/README.md`](tauri/README.md)) |
| `INSTALL.sh` | Installer for macOS and Linux |
| `INSTALL.ps1` | Installer for Windows |
| `*.png` | Hexagram glyphs (`01 Creative.png` … `64 … .png`) |
| `favicon.ico`, `favicon.png` | Site icons |
| `help_files/` | Assets from the old Word-exported help page (now unused) |
| `DEMO.html` | Early prototype, kept for reference |

## Deployment

The site is static and hosted at [radius.center](https://radius.center). Copy the files above (including `VERSION`, `manifest.json`, `icons/`, `iching.apk` and the desktop builds) to the `/iching/` directory of the web server — there is nothing to build or install. The Android and iOS build projects live in `iching-android/` and `iching-ios/` inside this folder; both are excluded from the repository by `.gitignore` and must not be uploaded to the web server. In `tauri/`, only `tauri/src/` (embedded in the binaries), `src-tauri/` and `scripts/` are source: `node_modules/`, `src-tauri/target/` and `src-tauri/gen/` are ignored.

## License

Released under the [MIT License](LICENSE).

The interpretations follow the Richard Wilhelm translation (English by Cary F. Baynes) and are reproduced as an aid to reflection.
