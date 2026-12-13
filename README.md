<h1 align="center">Manish</h1>

<p align="center">
  Rust core · Kotlin Compose shell · offline-first and native-first tools · Arch Linux / Omarchy
</p>

<p align="center">
  <a href="https://manish0467.github.io/portfolio">Portfolio</a> ·
  <a href="https://manish0467.github.io/portfolio/#demo">Live demo</a>
</p>

---

### What I work on

Most of what I build starts from the same annoyance: a tool that needs a network round-trip to do something the machine could already do locally.

That's why there's a Rust core under both my terminal and Android clients, why the file converter handles 255 formats without uploading anything, and why the YouTube client ranks recommendations on-device instead of asking a server.

The rest of my time goes into my Arch + Hyprland desktop. The window manager, bar and widgets are configured in Lua and versioned with GNU Stow, so a fresh install is one command.

## Projects

| Project | What it is | Stars |
|---|---|---|
| [tarane](https://github.com/manish0467/tarane) | Native YouTube Music for Android — Kotlin/Compose over a Rust core (ytm-rs) | ![](https://img.shields.io/github/stars/manish0467/tarane?style=flat-square&color=98c379) |
| [Gist](https://github.com/manish0467/Gist) | Keyboard-first native email client for Arch/Omarchy — Rust mail core, Qt/QML UI | ![](https://img.shields.io/github/stars/manish0467/Gist?style=flat-square&color=98c379) |
| [dotfiles](https://github.com/manish0467/dotfiles) | Full Omarchy/Hyprland desktop config — 18 GNU Stow packages (Lua · Shell) | ![](https://img.shields.io/github/stars/manish0467/dotfiles?style=flat-square&color=98c379) |
| [omarchy-arch-updates](https://github.com/manish0467/omarchy-arch-updates) | Omarchy shell widget for pending pacman/AUR updates and Arch Linux news alerts | ![](https://img.shields.io/github/stars/manish0467/omarchy-arch-updates?style=flat-square&color=98c379) |
| [omarchy-btrfs-snapshots](https://github.com/manish0467/omarchy-btrfs-snapshots) | Btrfs/Snapper snapshot manager widget and panel with rollback safety | ![](https://img.shields.io/github/stars/manish0467/omarchy-btrfs-snapshots?style=flat-square&color=98c379) |
| [omarchy-thermal-power](https://github.com/manish0467/omarchy-thermal-power) | System thermal metrics, throttling detection, battery and power-profile widget | ![](https://img.shields.io/github/stars/manish0467/omarchy-thermal-power?style=flat-square&color=98c379) |
| [omarchy-backup-freshness](https://github.com/manish0467/omarchy-backup-freshness) | Dotfiles and backup freshness indicator with interactive TUI diff inspector | ![](https://img.shields.io/github/stars/manish0467/omarchy-backup-freshness?style=flat-square&color=98c379) |
| [omarchy-keybindings-cheatsheet](https://github.com/manish0467/omarchy-keybindings-cheatsheet) | Searchable keybinding cheat sheet with personal notes and tags, layered over Omarchy's defaults | ![](https://img.shields.io/github/stars/manish0467/omarchy-keybindings-cheatsheet?style=flat-square&color=98c379) |

## Building on other people's work

Merged upstream pull requests.

| My fork | Upstream | Merged PRs |
|---|---|---|
| [Filee](https://github.com/manish0467/Filee) (C# · .NET) | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | [#360](https://github.com/KnifeLemon/Filee/pull/360) in-app updater and transactional installer (v2.1.0) · [#1273](https://github.com/KnifeLemon/Filee/pull/1273) Hyprland window rules · [#1317](https://github.com/KnifeLemon/Filee/pull/1317) Arch runtime docs · [#1486](https://github.com/KnifeLemon/Filee/pull/1486) Yazi plugin · [#1663](https://github.com/KnifeLemon/Filee/pull/1663) Flea integration |
| [Flow](https://github.com/manish0467/Flow) (Kotlin) | [Flow-Tube/Flow](https://github.com/Flow-Tube/Flow) | [#2551](https://github.com/Flow-Tube/Flow/pull/2551) Shorts links open in the player · [#2641](https://github.com/Flow-Tube/Flow/pull/2641) paged-grid key guard |
| [kleeamp](https://github.com/manish0467/kleeamp) (Kotlin) | [cliamp/kleeamp](https://github.com/cliamp/kleeamp) | [#29](https://github.com/cliamp/kleeamp/pull/29) configurable podcast skip controls |
| [pocket-dots](https://github.com/manish0467/pocket-dots) (Shell) | [diegoMalagrida/pocket-dots](https://github.com/diegoMalagrida/pocket-dots) | [#3](https://github.com/diegoMalagrida/pocket-dots/pull/3) installer consent check before modifying Omarchy Hyprland config |
| [PKGBUILDS](https://github.com/manish0467/PKGBUILDS) (PKGBUILD) | [Felitendo/PKGBUILDS](https://github.com/Felitendo/PKGBUILDS) | [#53](https://github.com/Felitendo/PKGBUILDS/pull/53) filee-bin GUI symlink, GNOME extension and Hyprland rules |
| [flea](https://github.com/manish0467/flea) (Rust) | [thisisgm/flea](https://github.com/thisisgm/flea) | [#447](https://github.com/thisisgm/flea/pull/447) grid row-wrapping navigation |

## Recent

I've been writing widgets for the Omarchy shell — pending pacman/AUR updates, Btrfs snapshots, thermal and power profiles, backup freshness. Each one fixes something I got tired of checking by hand. Alongside that: Tarane, a small native YouTube Music client for Android, and Gist, a keyboard-first email client for the desktop.

Upstream, that's a Linux in-app updater, Hyprland window rules, Arch runtime docs, and Yazi and Flea integrations in Filee; Shorts and grid-navigation fixes in Flow; podcast skip controls in kleeamp; an installer consent check in pocket-dots; and Arch packaging for Filee in PKGBUILDS.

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
