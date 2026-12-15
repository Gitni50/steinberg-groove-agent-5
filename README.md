<h1 align="center">Steinberg Groove Agent 5 - Pattern-Based Drum Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-dc2626?style=flat" alt="Version 2026"></p>

<p align="center"><i>Steinberg Groove Agent 5 - drum workstation, beat creation, acoustic kits, electronic kits, per-pad editing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Steinberg Groove Agent 5 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install Wizard for Windows</h2>
​
<p align="center">
  <a href="https://gitni50.github.io/steinberg-groove-agent-5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a Kit Browser filter for acoustic, electronic, and hybrid kits that remembers the last search across sessions.
* Fixed pad velocity response dropping notes when two MIDI controllers were mapped to the same pad.
* Improved pattern playback timing under heavy plugin load in the Beat Agent editor.
* Updated the sample import dialog to accept 32-bit float WAV and AIFF files without resampling.
* Removed the legacy 32-bit VST2 wrapper, leaving VST3 and standalone operation only.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 5.2.10 | 2026-02-18 | Kit Browser filters, velocity fix, pattern timing |
| 5.2.0 | 2025-11-04 | Per-pad FX chain editor, new electronic kits |
| 5.1.4 | 2025-07-22 | Sample import fixes, mixer preset recall |
| 5.1.0 | 2025-03-12 | Acoustic kit expansion, MIDI learn rework |
| 5.0.6 | 2024-10-29 | Crash on project reload, export slowdown fixed |

## Core features

* Combines acoustic and electronic drum kits in a single instrument with switchable agent modes.
* Builds beats from patterns in an integrated step and notation editor.
* Edits individual pads for tuning, level, envelopes, and per-pad effect chains.
* Imports WAV, AIFF, and FLAC samples into user kits and custom pad slots.
* Maps MIDI controllers to pads, patterns, and kit switching with a learn mode.
* Exports patterns and kits as MIDI files and standard audio stems.
* Ships as a VST3 plugin and as a standalone application for Windows.

## Migration from previous versions

Groove Agent 4 projects load in version 5, but the older VST2 wrapper is gone, so any host project that referenced the VST2 build needs its instrument slot repointed to the VST3 version. Kit files saved under the version 4 folder layout are copied automatically on first launch, and the old global settings file is no longer read; per-pad effect chains from version 4 are not carried over and must be rebuilt by hand.

Before upgrading, back up your kit and pattern folders from the Documents\Steinberg\Groove Agent 5 path, then run the version 5 installer and open the migration prompt on first launch to copy kits into the new library location. After the copy finishes, reopen your host projects and reassign any instrument slots that still point at the removed VST2 build.

## FAQ

### Do version 4 kit files still open in Groove Agent 5?

Yes. Kit and pattern files from version 4 are converted on import, though per-pad effect chains are dropped and need to be recreated in the new effect slots.

### Can I run Groove Agent 5 alongside an older version 4 install?

The VST3 build installs to a separate folder, so version 4 can stay installed, but both instruments will scan the same sample library location and may conflict over kit metadata.

### Where does Groove Agent 5 store user kits and patterns on Windows?
​
User content lives under Documents\Steinberg\Groove Agent 5, split into Kits, Patterns, and Samples subfolders. Moving that folder requires updating the library path in the plugin settings.

### Does Groove Agent 5 support multi-output routing to a host mixer?

Yes. Each pad and agent can be assigned to separate output channels, which appear as additional buses in the host when multi-output mode is enabled.

## Notes

Steinberg and Groove Agent are trademarks of Steinberg Media Technologies GmbH. Windows is a trademark of Microsoft Corporation. File formats and host compatibility follow the versions documented by the vendor.

<!-- m:4ef6cbd466 -->
