<h1 align="center">Spitfire Audio Symphonic Strings - Orchestral String Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat" alt="Version 2026"></p>

<p align="center"><i>Spitfire Audio Symphonic Strings - orchestral string library, section ensembles, articulation switching, mic positions, film scoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Symphonic Strings on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://north-pro64.github.io/spitfire-audio-symphonic-strings/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added articulation keyswitch remapping per patch, with a new Articulations panel in the plugin window that saves alongside each preset in .sps files.
* Improved sample streaming so loading a full five-section ensemble on a Windows 10/11 machine now completes with fewer disk reads and lower RAM spikes during the first pass.
* Fixed a bug where mix mic position changes did not persist after reopening a project in Reaper, causing reverts to the close-mic default.
* Removed the legacy 32-bit VST2 build; Windows 10/11 hosts now load only the 64-bit VST3 and AAX versions.
* Updated the bundled sample engine runtime to 4.1.2, which reduced CPU use on short spiccato articulations by roughly eight percent.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 4.2.0 | 2026-02-11 | Per-patch keyswitch remapping, streaming improvements, VST2 removed |
| 4.1.3 | 2025-11-18 | Fix for mic mix persistence, articulation panel layout corrections |
| 4.1.2 | 2025-09-02 | New col legno patch, engine runtime 4.1.0, installer cleanup |
| 4.1.1 | 2025-06-24 | Spiccato latency fix, improved legato transition timing |
| 4.1.0 | 2025-03-13 | Five-section ensemble balance pass, mic position volume rework |

## Core features

* Ships five section ensembles: violins I, violins II, violas, cellos and basses, each with its own articulation set.
* Switches articulations from the plugin window or via MIDI keyswitches, including short, long and divisi options.
* Provides six mix mic positions per section, from close to ambient, adjustable independently and saved with the preset.
* Loads as a 64-bit VST3 or AAX instrument in Windows 10/11 hosts and standalone.
* Streams samples from disk with a configurable preload buffer, so partial section loads keep memory use down.
* Supports MIDI CC mapping for dynamics, expression and vibrato depth on every long articulation.
* Stores user patches, mic mixes and keyswitch layouts in .sps preset files under the user library folder.

## Migration from previous versions

Version 4.2.0 drops the 32-bit VST2 build and moves preset storage from the old registry key into the `Documents\Spitfire Audio\Symphonic Strings` folder. Projects that referenced the VST2 plugin will open with a missing plugin warning until they are repointed to the VST3 entry. Existing .sps presets are read in place, but keyswitch assignments made under version 4.0 or earlier do not carry over automatically because the mapping format changed.

Back up your `.sps` files and your old plugin presets folder before updating. Install 4.2.0 over the previous version, open each affected project, replace the VST2 instance with the VST3 one, then re-import your mic mixes from the backup through the Mix panel Load button. Keyswitch layouts need to be rebuilt once in the new Articulations panel.
​
## FAQ

### Why does my project ask for a plugin that no longer appears in the list?

The VST2 build was removed in 4.2.0. Replace the missing instance with the VST3 entry, then re-select the preset and mic mix from your backup.

### Can I keep different mic mixes for the same patch in one project?
​
Yes. The Mix panel stores each position setup in the preset, and you can save separate .sps variants and switch between them per track or per instance.

### Where are my presets after the update?

They moved to `Documents\Spitfire Audio\Symphonic Strings\Presets`. Previously they lived in the Windows registry under the Spitfire Audio key.

### Does the library stream from an external drive?

Yes, provided the drive is connected over USB 3.0 or better and the preload buffer in settings is raised for slower media.

## Notes

Spitfire Audio, Symphonic Strings and the Spitfire Audio logo are trademarks of Spitfire Audio Holdings Ltd. Windows is a trademark of Microsoft Corporation. This page describes the Windows 10/11 desktop build; sample content and licensing remain governed by Spitfire Audio's own terms.

<!-- m:5ef5e1f328 -->

