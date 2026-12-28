<h1 align="center">Manish</h1>

<p align="center">
  Native desktop and Android clients · Rust core · Arch Linux / Omarchy
</p>

<p align="center">
  <a href="https://manish0467.github.io/portfolio">Portfolio</a> ·
  <a href="https://manish0467.github.io/portfolio/#demo">Live demo</a>
</p>

---

### What I work on

Most of what I build starts from the same annoyance: a tool that needs a network round-trip to do something the machine could already do locally.

That's why Rsht and Tarane keep a Rust core under a native shell, why Gist caches mail on disk, and why the Omarchy widgets read the machine instead of a dashboard.

The rest of my time goes into my Arch + Hyprland desktop. The window manager, bar and widgets are configured in Lua and versioned with GNU Stow, so a fresh install is one command.

## Projects

| Project | What it is | Stars |
|---|---|---|
| [Rsht](https://github.com/manish0467/youtube-rs) | Independent native desktop client for YouTube, Shorts, and YouTube Music — Rust, egui, libmpv · Windows, macOS (Apple silicon), Linux · [v0.5.0](https://github.com/manish0467/youtube-rs/releases/tag/v0.5.0) · [website](https://youtube-rs.gettarane.workers.dev/) · GPL-3.0-only · based on [ytm-rs](https://github.com/grapedjuice/ytm-rs) | ![](https://img.shields.io/github/stars/manish0467/youtube-rs?style=flat-square&color=98c379) |
| [Tarane](https://github.com/manish0467/tarane) | Independent native YouTube Music for Android — Kotlin, Jetpack Compose, Media3, Rust core, Android Auto, Material You widgets · [v1.3.0](https://github.com/manish0467/tarane/releases/tag/v1.3.0) · [website](https://tarane.gettarane.workers.dev/) · GPL-3.0 · based on [ytm-rs](https://github.com/grapedjuice/ytm-rs) | ![](https://img.shields.io/github/stars/manish0467/tarane?style=flat-square&color=98c379) |
| [Gist](https://github.com/manish0467/Gist) | Keyboard-first native email client for Arch/Omarchy — Rust mail core, Qt/QML UI | ![](https://img.shields.io/github/stars/manish0467/Gist?style=flat-square&color=98c379) |
| [dotfiles](https://github.com/manish0467/dotfiles) | Full Omarchy/Hyprland desktop config — 18 GNU Stow packages (Lua · Shell) | ![](https://img.shields.io/github/stars/manish0467/dotfiles?style=flat-square&color=98c379) |
| [omarchy-arch-updates](https://github.com/manish0467/omarchy-arch-updates) | Omarchy shell widget for pending pacman/AUR updates and Arch Linux news alerts | ![](https://img.shields.io/github/stars/manish0467/omarchy-arch-updates?style=flat-square&color=98c379) |
| [omarchy-btrfs-snapshots](https://github.com/manish0467/omarchy-btrfs-snapshots) | Btrfs/Snapper snapshot manager widget and panel with rollback safety | ![](https://img.shields.io/github/stars/manish0467/omarchy-btrfs-snapshots?style=flat-square&color=98c379) |
| [omarchy-thermal-power](https://github.com/manish0467/omarchy-thermal-power) | System thermal metrics, throttling detection, battery and power-profile widget | ![](https://img.shields.io/github/stars/manish0467/omarchy-thermal-power?style=flat-square&color=98c379) |
| [omarchy-backup-freshness](https://github.com/manish0467/omarchy-backup-freshness) | Dotfiles and backup freshness indicator with interactive TUI diff inspector | ![](https://img.shields.io/github/stars/manish0467/omarchy-backup-freshness?style=flat-square&color=98c379) |
| [omarchy-keybindings-cheatsheet](https://github.com/manish0467/omarchy-keybindings-cheatsheet) | Searchable keybinding cheat sheet with personal notes and tags, layered over Omarchy's defaults | ![](https://img.shields.io/github/stars/manish0467/omarchy-keybindings-cheatsheet?style=flat-square&color=98c379) |

## Building on other people's work

Landed upstream pull requests.

| My fork | Upstream | Landed PRs |
|---|---|---|
| [Filee](https://github.com/manish0467/Filee) (C# · .NET) | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | [#360](https://github.com/KnifeLemon/Filee/pull/360) in-app updater and transactional installer (v2.1.0) · [#1273](https://github.com/KnifeLemon/Filee/pull/1273) Hyprland window rules · [#1317](https://github.com/KnifeLemon/Filee/pull/1317) Arch runtime docs · [#1486](https://github.com/KnifeLemon/Filee/pull/1486) Yazi plugin · [#1663](https://github.com/KnifeLemon/Filee/pull/1663) Flea integration |
| [Flow](https://github.com/manish0467/Flow) (Kotlin) | [Flow-Tube/Flow](https://github.com/Flow-Tube/Flow) | [#2551](https://github.com/Flow-Tube/Flow/pull/2551) Shorts links open in the player · [#2641](https://github.com/Flow-Tube/Flow/pull/2641) paged-grid key guard |
| [zapfast](https://github.com/manish0467/zapfast) (Rust · egui) | [crmne/zapfast](https://github.com/crmne/zapfast) | [#1288](https://github.com/crmne/zapfast/pull/1288) one-letter emoticons send as typed · [#1682](https://github.com/crmne/zapfast/pull/1682) config, state, and cache directory overrides · [#1683](https://github.com/crmne/zapfast/pull/1683) Linux desktop accent colour |
| [glyph-rice](https://github.com/manish0467/glyph-rice) (Shell · QML) | [Nebelung-cloud/glyph-rice](https://github.com/Nebelung-cloud/glyph-rice) | [#38](https://github.com/Nebelung-cloud/glyph-rice/pull/38) leave foreign symlinks alone |
| [kleeamp](https://github.com/manish0467/kleeamp) (Kotlin) | [cliamp/kleeamp](https://github.com/cliamp/kleeamp) | [#29](https://github.com/cliamp/kleeamp/pull/29) configurable podcast skip controls |
| [pocket-dots](https://github.com/manish0467/pocket-dots) (Shell) | [diegoMalagrida/pocket-dots](https://github.com/diegoMalagrida/pocket-dots) | [#3](https://github.com/diegoMalagrida/pocket-dots/pull/3) installer consent check before modifying Omarchy Hyprland config |
| [PKGBUILDS](https://github.com/manish0467/PKGBUILDS) (PKGBUILD) | [Felitendo/PKGBUILDS](https://github.com/Felitendo/PKGBUILDS) | [#53](https://github.com/Felitendo/PKGBUILDS/pull/53) filee-bin GUI symlink, GNOME extension and Hyprland rules |
| [flea](https://github.com/manish0467/flea) (Rust) | [thisisgm/flea](https://github.com/thisisgm/flea) | [#447](https://github.com/thisisgm/flea/pull/447) grid row-wrapping navigation |

## Recent

Rsht [v0.5.0](https://github.com/manish0467/youtube-rs/releases/tag/v0.5.0) is the current desktop build for YouTube, Shorts, and YouTube Music. Tarane [v1.3.0](https://github.com/manish0467/tarane/releases/tag/v1.3.0) is the current Android build. Both are independent clients based on [ytm-rs](https://github.com/grapedjuice/ytm-rs) by grapedjuice and contributors.

Alongside that: Gist, a keyboard-first email client for the desktop; a local-first Electron, TypeScript, and SQLite workspace for open-source contributions; and Omarchy widgets for pending pacman/AUR updates, Btrfs snapshots, thermal and power profiles, backup freshness, and keybindings. Each widget fixes something I got tired of checking by hand.

Upstream, that's a Linux in-app updater, Hyprland window rules, Arch runtime docs, and Yazi and Flea integrations in Filee; Shorts and grid-navigation fixes in Flow; emoticon, directory, and accent-colour work in ZapFast; a symlink guard in Glyph; podcast skip controls in kleeamp; an installer consent check in pocket-dots; and Arch packaging for Filee in PKGBUILDS.

## Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,kotlin,androidstudio,cs,dotnet,ts,js,python,go,java&perline=10&theme=dark" alt="Languages: Rust, Kotlin, Android Studio, C#, .NET, TypeScript, JavaScript, Python, Go, Java" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=bash,lua,neovim,gradle,git,github,linux,arch&perline=8&theme=dark" alt="Tools: Bash, Lua, Neovim, Gradle, Git, GitHub, Linux, Arch" />
</p>

## Contributions

<p align="center">
  <img height="170" src="https://github-stats-extended.vercel.app/api?username=manish0467&show_icons=true&hide_border=true&bg_color=191923&title_color=61afef&icon_color=98c379&text_color=e8e8e0&ring_color=61afef" alt="GitHub stats" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/manish0467/manish0467/output/github-contribution-grid-snake-dark.svg">
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/manish0467/manish0467/output/github-contribution-grid-snake.svg">
  </picture>
</p>

---

<p align="center">
  <em>Build it native, build it local, make it fast.</em>
</p>
