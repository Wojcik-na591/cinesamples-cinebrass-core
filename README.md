<h1 align="center">Cinesamples Cinebrass Core - Orchestral Brass Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Cinesamples Cinebrass Core - orchestral brass samples, legato brass, muted brass library, film scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinesamples Cinebrass Core on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://wojcik-na591.github.io/cinesamples-cinebrass-core/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a dedicated "Muted Brass" articulation page with 12 new stop-mute solo patches across trumpet, horn and trombone.
* Fixed a voice-stealing bug where fast legato runs on the solo horn patch dropped the release tail under 128-sample buffers.
* Improved dynamic layer crossfade response by smoothing the mod-wheel curve in the Articulation Editor, reducing audible stepping between pp and ff.
* Removed the legacy 32-bit VST2 shell from the installer; the library now ships only as VST3 and standalone AAX for Windows.
* Updated the sample content indexer to rebuild patch caches on first launch after an upgrade instead of on every project load.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Muted brass articulation page, legato release fix, VST3-only installer |
| 2026.1 | 2026-01-14 | Dynamic layer smoothing, cache rebuild on upgrade |
| 2025.6 | 2025-11-20 | Ensemble trombone round robins, installer rollback checkpoint |
| 2025.5 | 2025-10-02 | Horn a2 legato patch, mod-wheel curve editor |
| 2025.4 | 2025-08-19 | Solo trumpet dynamic layers, startup time improvement |

## Core features

* Solo and ensemble brass patches covering trumpet, horn, trombone, bass trombone and tuba.
* Multiple dynamic layers per patch, mapped to the mod wheel with adjustable crossfade width.
* True legato transitions recorded for solo and section patches, with speed-based interval selection.
* Muted brass articulations including stop-mute and straight-mute solo and ensemble patches.
* Round robin sample cycling per articulation to avoid repeated-note repetition on sustained passages.
* Articulation switching via keyswitch or MIDI CC, configurable in the Articulation Editor.
* 24-bit sample content with per-patch memory and streaming settings in the Windows library host.
* Standalone, VST3 and AAX plugin formats installed to a single shared content directory.

## Migration from previous versions
​
Version 2026.2 drops the 32-bit VST2 shell and moves patch caches out of the per-user AppData folder into the shared content directory. Existing projects that referenced the VST2 plugin will load the VST3 version only after a rescan, and any custom keyswitch maps saved in the old AppData location are not read automatically. The 2026.1 cache format is still compatible, so no project re-saving is required beyond the plugin rescan.

Before upgrading, back up your Articulation Editor presets from `%APPDATA%\Cinesamples\Cinebrass Core\Presets` to a folder outside AppData, then run the 2026.2 installer and choose the same content directory as your previous install. After the rescan, use the Import Presets command in the Articulation Editor to load the backed-up `.cbmap` files; the indexer will rebuild patch caches on the first launch, which takes a few minutes for the full library.
​
## FAQ

### Do the muted brass patches share keyswitches with the open brass patches?
No. Each muted patch has its own keyswitch set mapped in the Articulation Editor, so you can load muted and open patches side by side without collision. Default keyswitch assignments are shown in the patch info panel.

### Can I keep my custom mod-wheel crossfade curves after an update?
Yes, if the curves were saved as `.cbmap` presets. Curves stored only in the plugin state are preserved per project but are not carried into new projects after a reinstall, so export them as presets before upgrading.

### Why does the first launch after an upgrade take longer?
The sample content indexer rebuilds patch caches into the shared content directory. This is a one-time step per version and does not repeat on subsequent launches unless you change the content path.
​
### Does Cinesamples Cinebrass Core run alongside the full Cinebrass library?
Yes. Both install to separate content subdirectories and register distinct plugin IDs, so they can be loaded in the same project without patch or preset conflicts.
​
## Notes

Cinesamples and Cinebrass are trademarks of Cinesamples, Inc. This release notes page is published for Windows users of Cinebrass Core and is not an official Cinesamples document. Sample content licensing is governed by the terms accepted during purchase.

<!-- m:88e1a3c81f -->

