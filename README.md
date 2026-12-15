<h1 align="center">Vmix Pro - Live Video Production and Switching on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Vmix Pro - live production software, multi-camera mixing, NDI input, streaming output</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vmix Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Click to Install</h2>

<p align="center">
  <a href="https://forgeskyriver9440.github.io/vmix-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-input audio sync offset control in the Audio Mixer, adjustable in 1 ms steps without restarting the stream.
* Fixed a freeze in the NDI input list when a source dropped off the network mid-scan and reconnected under a different name.
* Improved GPU compositing for layered overlays, reducing frame render time on 4K projects with more than eight active layers.
* Removed the legacy Flash output option from the Streaming settings dialog along with its related registry keys.
* Updated the bundled NDI runtime to 6.2, which adds discovery over IPv6 on networks without DHCP.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Audio sync offsets, NDI 6.2 runtime, overlay render speedup |
| 2026.1 | 2026-01-14 | Scene preset export, tally light fixes, codec updates |
| 25.4.2 | 2025-11-20 | Hotkey conflicts, record path bug, input rename stability |
| 25.4.1 | 2025-10-29 | Virtual set lighting, SRT reconnect logic, crash on exit |
| 25.4 | 2025-10-08 | Multi-view layouts, replay buffer, XML project format |

## Core features

* Mix up to 1000 live video inputs with hardware-accelerated switching and transitions.
* Accept NDI and NDI HX sources from the local network, with discovery, tally, and audio return.
* Stream to RTMP, SRT, and HLS targets simultaneously while recording locally in the same session.
* Route audio through per-input faders, EQ, compression, and gain groups in the Audio Mixer.
* Build layered scenes from inputs, titles, images, and video clips, then recall them from a controller or hotkeys.
* Output to multiple targets across HDMI, SDI, and virtual display adapters with independent resolutions.
* Control the switch from a web browser, MIDI device, or the built-in scripting and API interface.
* Replay live footage from a rolling buffer and send the clipped segment back into the production.

## Migration from previous versions
​
The 26.x line replaces the older binary project files with the XML-based project format introduced in 25.4. Projects saved by 26.x cannot be opened in 24.x or earlier. The legacy Flash output option and its registry keys are gone, and any streaming preset that pointed at it now falls back to RTMP. Custom control layouts and hotkey profiles moved from the application folder to your Windows user profile under Documents.

Before upgrading, open File > Export Backup in your current build and save the archive to a drive outside the Vmix Pro install folder. After installing 26.x, run File > Import Backup from the new build to restore inputs, scenes, titles, and hotkey profiles. Review the streaming targets in Settings > Outputs once, since presets tied to the removed Flash output will need reassignment to RTMP or SRT.
​
## FAQ

### Can a source be added while the stream is already live?
​
Yes. Inputs added in the middle of a session appear immediately in the input list and can be assigned to scenes or the multi-view without interrupting the stream. Existing outputs keep their current encode settings until you change them.

### What happens to my hotkeys after the profile location changes?

Hotkey profiles are copied into the user profile folder during the first launch of 26.x. If a shortcut collides with an existing default, the editor flags the conflict and lets you reassign it rather than silently dropping the binding.

### Why does the multi-view show black tiles for some NDI inputs?

NDI sources that are offline or reachable only over a segment blocked by the Windows firewall will still list by name but render black. Check that the NDI runtime is allowed on the private network profile in Windows Defender Firewall.

### How do I roll back if a project fails to open?

Keep the pre-upgrade backup archive and the installer for the previous version. Uninstalling 26.x and reinstalling the older build restores project compatibility, but settings and presets written by 26.x will not load in the older version.

## Notes

Vmix Pro is a product of Studio Coast Pty Ltd. NDI is a trademark of Vizrt NDI AB. Windows is a trademark of Microsoft Corporation. Version numbers and release dates listed here reflect the publisher's release history and may differ from regional store listings.

<!-- m:bed1c31da0 -->

