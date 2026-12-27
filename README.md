# BrewVisual

<h3 align="center">Your Homebrew apps, tools, and updates — in one native Mac app.</h3>

<p align="center">
  <a href="https://github.com/felix-lorenz/brewvisual/releases/latest"><img src="https://img.shields.io/github/v/release/felix-lorenz/brewvisual?label=release&amp;color=F2BD57" alt="Latest stable release"></a>
  <a href="#install"><img src="https://img.shields.io/badge/macOS-26%2B-808080?logo=apple&amp;logoColor=white" alt="Requires macOS 26 or later"></a>
  <a href="https://github.com/felix-lorenz/brewvisual/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffelix-lorenz%2Fbrewvisual%2Fmain%2Fassets%2Fbadges%2Fdownloads.json" alt="Total DMG and ZIP downloads across all releases" title="DMG and ZIP downloads across all releases, including betas; updated every six hours"></a>
</p>

![BrewVisual catalog with Signal ready to install, app categories, popular packages, and new arrivals](assets/screenshots/catalog-overview.png)

BrewVisual gives you a native Mac interface for [Homebrew](https://brew.sh/). Install apps from the catalog, manage command-line tools, and choose which updates to run from your menu bar.

## Install

BrewVisual runs on **Apple Silicon Macs with macOS 26 or later**. It supports English and German.

**Download the app**

[Download the DMG](https://github.com/felix-lorenz/brewvisual/releases/latest/download/BrewVisual.dmg), open it, and drag `BrewVisual.app` to Applications. If you don’t have Homebrew yet, BrewVisual can install it during setup.

**Install with Homebrew**

```sh
brew install --cask felix-lorenz/tap/brewvisual
```

Published downloads are signed with an Apple Developer ID certificate and notarized by Apple.

## Features

- **Discover apps.** Browse categories, popular apps, and new arrivals. Save apps for later or install them directly from the catalog. [CaskFlow](https://github.com/alielsokary/CaskFlow) provides catalog metadata.
- **Choose what to update.** Select individual updates or run them all from the main window or menu bar. Pause Homebrew updates for apps that have their own updater.
- **Automate tool updates.** Schedule checks and let BrewVisual update eligible tools and libraries automatically. App updates stay manual. Automatic downloads pause on metered connections and in Low Data Mode.
- **Manage installed software.** Remove or pin packages and bring compatible apps already on your Mac under Homebrew management.
- **Search across sources.** Add or remove third-party taps and search them alongside Homebrew’s apps, tools, and libraries.
- **Review storage use.** See how much space packages and downloads use, preview cleanup candidates, and run Homebrew diagnostics.
- **Troubleshoot commands.** Follow live output, search past operations in Activity, and jump to errors in the logs.

## Screenshots

BrewVisual 0.18.0 on macOS 27 with sample data. [Explore the interactive app tour](https://brewvisual.app/#features).

<p align="center">
  <img src="assets/screenshots/menu-bar-overlay.png" alt="Five available updates in the menu bar, with only Firefox and Rectangle selected" width="386">
</p>

<p align="center"><em>Update Firefox and Rectangle now and leave the other three updates for later.</em></p>

<details>
<summary><strong>Follow an installation in the catalog</strong></summary>

![Rectangle downloading in the catalog, with progress and transfer speed at the bottom of the window](assets/screenshots/dashboard.png)

</details>

<details>
<summary><strong>Schedule checks and automatic tool updates</strong></summary>

![Update settings with checks every six hours and automatic updates for tools and libraries enabled](assets/screenshots/update-settings.webp)

</details>

<details>
<summary><strong>Check storage use before cleanup</strong></summary>

![Maintenance showing 8.34 GB in use and an estimated 240 MB available for cleanup](assets/screenshots/maintenance.webp)

</details>

<details>
<summary><strong>Inspect a Homebrew command in Activity</strong></summary>

![Activity showing the command, duration, and output of a successful Git upgrade](assets/screenshots/activity.webp)

</details>

## Permissions

- **App Management.** macOS may require this permission to install, update, or remove apps. Enable BrewVisual in **System Settings → Privacy & Security → App Management** when needed. If an update error names **BrewVisual Updater**, review access for that helper separately.
- **Administrator authorization.** Homebrew setup and some installations may require an administrator password. BrewVisual requests your password only when needed, passes it only to `sudo`, and never stores it or includes it in command logs.

## Privacy

BrewVisual does not collect usage analytics or send telemetry. Homebrew analytics are also disabled for commands started by BrewVisual.

The app makes network requests to load package and catalog data, icons, release notes, and software downloads. The services involved receive normal connection information, including your IP address.

## Feedback and support

Found a bug or have an idea? [Open a GitHub issue](https://github.com/felix-lorenz/brewvisual/issues). Include your BrewVisual, macOS, and Homebrew versions, steps to reproduce the problem, and relevant command output. Remove personal information before sharing screenshots or logs.

You can support BrewVisual by [starring the project](https://github.com/felix-lorenz/brewvisual) or [buying Felix a coffee on Ko-fi](https://ko-fi.com/felixlorenz).

## About this repository

This repository contains BrewVisual documentation, screenshots, and [release notes and downloads](https://github.com/felix-lorenz/brewvisual/releases). The source code is private.

BrewVisual is an independent app and is not affiliated with or endorsed by the Homebrew project.
