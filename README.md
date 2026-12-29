<h1 align="center">
  <img src="assets/app-icon.png" width="88" alt=""><br>
  BrewVisual
</h1>

<h3 align="center">Discover, install, and update Mac software without opening Terminal.</h3>

<p align="center">
  Free to use · Native Mac app · Apple Silicon · No tracking
</p>

<p align="center">
  <a href="https://github.com/felix-lorenz/brewvisual/releases/latest"><img src="https://img.shields.io/github/v/release/felix-lorenz/brewvisual?label=release&amp;color=F2BD57" alt="Latest stable release"></a>
  <a href="#install"><img src="https://img.shields.io/badge/macOS-26%2B-808080?logo=apple&amp;logoColor=white" alt="Requires macOS 26 or later"></a>
  <a href="https://github.com/felix-lorenz/brewvisual/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffelix-lorenz%2Fbrewvisual%2Fmain%2Fassets%2Fbadges%2Fdownloads.json" alt="Total DMG and ZIP downloads across all releases" title="DMG and ZIP downloads across all releases, including betas; updated every six hours"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/felix-lorenz/brewvisual/releases/latest/download/BrewVisual.dmg">Download for macOS</a></strong> ·
  <a href="#install-with-homebrew">Install with Homebrew</a> ·
  <a href="https://brewvisual.app/#features">Interactive tour</a>
</p>

![BrewVisual catalog with Signal ready to install, app categories, popular packages, and new arrivals](assets/screenshots/catalog-overview.png)

BrewVisual is a native Mac app for [Homebrew](https://brew.sh/). If you’re new to Homebrew, start with the app catalog. If you already use it, your installed apps and command-line tools appear in the library. When updates are ready, choose what to install right from your menu bar.

## Install

**Requires macOS 26 or later on Apple Silicon.** Available in English and German.

BrewVisual is **signed with an Apple Developer ID certificate and notarized by Apple**.

### Download the app

[Download the DMG](https://github.com/felix-lorenz/brewvisual/releases/latest/download/BrewVisual.dmg), open it, and drag `BrewVisual.app` to Applications. If you don’t have Homebrew yet, BrewVisual can install it during setup.

### Install with Homebrew

```sh
brew install --cask felix-lorenz/tap/brewvisual
```

## Features

- **Discover apps.** Browse categories, popular apps, and new arrivals. Install an app from the catalog or save it for later.
- **Bring existing apps into Homebrew.** Compare versions and choose which compatible apps on your Mac to manage with Homebrew.
- **Update from the menu bar.** Pick individual updates or install them all. Follow progress and review the results without opening the main window.
- **Avoid conflicting updaters.** Prefer an app’s own updater? Pin the app to pause its Homebrew updates.
- **Automate tool updates.** Schedule checks and let BrewVisual update eligible tools and libraries. Automatic downloads pause on metered connections and in Low Data Mode.
- **Manage packages across sources.** Search Homebrew and third-party repositories (taps) together. Add or remove taps, pin tools to a version, and uninstall packages.
- **Preview cleanup.** See what’s taking up space, review what Homebrew can remove, and check the estimated savings before confirming.
- **Troubleshoot problems.** Run Homebrew diagnostics, follow live output, and search past operations in Activity to jump straight to errors.

## Screenshots

BrewVisual 0.18.0 on macOS 27 with sample data. [Explore the interactive tour](https://brewvisual.app/#features).

<p align="center">
  <a href="https://raw.githubusercontent.com/felix-lorenz/brewvisual/main/assets/screenshots/menu-bar-overlay.png"><img src="assets/screenshots/menu-bar-overlay.png" width="386" alt="Five available updates in the menu bar, with Firefox and Rectangle selected"></a>
  <br>
  <em>Update Firefox and Rectangle now and leave the other three for later.</em>
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/felix-lorenz/brewvisual/main/assets/screenshots/dashboard.png"><img src="assets/screenshots/dashboard.png" width="100%" alt="Rectangle downloading in the catalog with progress and transfer speed"></a><br>
      <strong>App installation</strong><br>
      Follow the download in the catalog.
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/felix-lorenz/brewvisual/main/assets/screenshots/update-settings.webp"><img src="assets/screenshots/update-settings.webp" width="100%" alt="Update checks every six hours with automatic tool and library updates enabled"></a><br>
      <strong>Automatic updates</strong><br>
      Set a schedule for tools and libraries.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/felix-lorenz/brewvisual/main/assets/screenshots/maintenance.webp"><img src="assets/screenshots/maintenance.webp" width="100%" alt="Maintenance showing 8.34 GB in use and an estimated 240 MB available for cleanup"></a><br>
      <strong>Storage and cleanup</strong><br>
      Preview how much space you could free.
    </td>
    <td width="50%" align="center" valign="top">
      <a href="https://raw.githubusercontent.com/felix-lorenz/brewvisual/main/assets/screenshots/activity.webp"><img src="assets/screenshots/activity.webp" width="100%" alt="Activity showing the command, duration, and output of a successful Git upgrade"></a><br>
      <strong>Activity and logs</strong><br>
      Inspect the output of a Git upgrade.
    </td>
  </tr>
</table>

## Permissions

- **App Management.** macOS may require this permission to install, update, or remove apps. Enable BrewVisual in **System Settings → Privacy & Security → App Management** when needed. If an update error names **BrewVisual Updater**, review access for that helper separately.
- **Administrator authorization.** Homebrew setup and some installations may require an administrator password. BrewVisual requests your password only when needed, passes it only to `sudo`, and never stores it or includes it in command logs.

## Privacy

BrewVisual does not collect usage analytics or send telemetry. Homebrew analytics are also disabled for commands started by BrewVisual.

The app makes network requests to load package and catalog data, icons, release notes, and software downloads. The services involved receive normal connection information, including your IP address.

## FAQ

<details>
<summary><strong>Is BrewVisual free?</strong></summary>

Yes. BrewVisual is free to use. Donations are optional.

</details>

<details>
<summary><strong>Do I need Homebrew installed?</strong></summary>

BrewVisual uses Homebrew to manage packages. If you’re new to Homebrew, [download the DMG](https://github.com/felix-lorenz/brewvisual/releases/latest/download/BrewVisual.dmg) and follow the setup steps when you first open BrewVisual.

</details>

<details>
<summary><strong>Can I manage apps I installed manually?</strong></summary>

Yes, if Homebrew has a compatible package. Open **Adopt apps** in the sidebar to compare your local version with the Homebrew version. Scanning leaves your apps unchanged. You choose which apps to adopt.

</details>

<details>
<summary><strong>Can I still use Homebrew in Terminal?</strong></summary>

Yes. You can manage the same packages with `brew` in Terminal and in BrewVisual as long as both use the same Homebrew installation.

</details>

<details>
<summary><strong>Does BrewVisual update apps automatically?</strong></summary>

You choose when to install app updates. For tools and libraries, you can turn on **Automatically update tools and libraries** in **Settings → Updates**. It’s off by default. Apps with their own updater can still update independently.

</details>

<details>
<summary><strong>Why does BrewVisual need administrator access?</strong></summary>

Homebrew setup and some package installers may need permission to write to protected locations. BrewVisual only asks when a step requires it. See [Permissions](#permissions) for how it handles your password.

</details>

## Feedback and support

- [Report a bug](https://github.com/felix-lorenz/brewvisual/issues/new?title=Bug%3A%20&body=%23%23%23%20What%20happened%3F%0A%0A%0A%23%23%23%20Steps%20to%20reproduce%0A%0A1.%20%0A%0A%23%23%23%20What%20did%20you%20expect%3F%0A%0A%0A%23%23%23%20Versions%0A%0A-%20BrewVisual%3A%20%0A-%20macOS%3A%20%0A-%20Homebrew%3A%20%0A%0A%23%23%23%20Relevant%20logs%20or%20screenshots%0A%0ARemove%20personal%20information%20before%20sharing.) with steps to reproduce it and your BrewVisual, macOS, and Homebrew versions. Remove personal information from screenshots and logs.
- [Request a feature](https://github.com/felix-lorenz/brewvisual/issues/new?title=Feature%20request%3A%20&body=%23%23%23%20What%20would%20you%20like%20to%20do%3F%0A%0A%0A%23%23%23%20How%20would%20this%20help%20you%3F%0A%0A) and tell us what you’d like to do and how it would help.
- [Browse existing issues](https://github.com/felix-lorenz/brewvisual/issues) to follow a discussion or share more details.

If BrewVisual helps you, you can [star the project](https://github.com/felix-lorenz/brewvisual) or support development on Ko-fi.

<a href="https://ko-fi.com/felixlorenz"><img src="https://img.shields.io/badge/Support%20on%20Ko--fi-434B57?logo=kofi&amp;logoColor=white" alt="Support Felix on Ko-fi"></a>

## About this repository

This repository contains BrewVisual documentation, screenshots, and [release notes and downloads](https://github.com/felix-lorenz/brewvisual/releases). The source code is private.

Thanks to [CaskFlow](https://github.com/alielsokary/CaskFlow) for the catalog metadata.

BrewVisual is an independent app and is not affiliated with or endorsed by the Homebrew project.
