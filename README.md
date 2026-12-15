<h1 align="center">Xsplit Vcam Premium - Virtual Camera Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-166534?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Xsplit Vcam Premium - virtual camera, webcam replacement, background removal, remote presenting</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Xsplit Vcam Premium on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>

<p align="center">
  <a href="https://judithroy33.github.io/xsplit-vcam-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added per-application camera profiles so Zoom, Teams, and OBS can each load a different background and framing preset.
* Improved background removal edge stability on hair and chair backs during low-light calls and streams.
* Fixed a crash that occurred when a USB webcam was unplugged while the virtual camera device was still in use.
* Removed the legacy mirror control from the Camera settings pane; mirroring now lives under Effects > Transform.
* Updated the bundled virtual camera driver to reduce first-frame delay after the device is selected in a conferencing app.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Per-app profiles, edge stability fix, driver update |
| 2025.11 | 2025-11-04 | Color key effect, resolution presets, audio sync fix |
| 2025.8 | 2025-08-19 | GPU decode path, green screen tuning, import fixes |
| 2025.5 | 2025-05-27 | Background blur strength, OBS handoff, crash fix |
| 2025.2 | 2025-02-06 | Scene duplication, hotkey rebinding, driver rollback |

## Core features

* Replaces any webcam feed with a virtual camera device visible to Zoom, Teams, Meet, Discord, and OBS.
* Applies background removal against a chroma key or a solid color backdrop.
* Loads still images and video files as backgrounds, including front and rear keepsakes per profile.
* Crops, scales, and rotates the source feed inside the Effects pane before it reaches the virtual device.
* Sets frame rate and resolution caps per camera source to match the target application.
* Supports global hotkeys to toggle the feed on and off during a call.
* Exports and imports full scene configurations as a single preset file.

## Migration from previous versions

Version 2026.2 moves mirror and flip controls out of the Camera pane and into Effects > Transform, and it replaces the old single background slot with per-application profiles. Existing scenes still load, but camera mirroring will revert to the default until it is reapplied under the new location. The Virtual Camera device name is unchanged, so apps that already selected it do not need to be reconfigured.

Before upgrading, open Settings > Backup and choose Export to save your current presets as a `.vcampreset` file. Run the 2026.2 installer over the existing installation, then use Settings > Backup > Import to restore the presets. If you keep a copy of the previous installer, rolling back also requires reimporting the same preset file.

## FAQ

### Why does my conferencing app show two Xsplit Vcam entries?
​
Older driver installs are not always removed by the installer. Open Device Manager under Imaging devices, uninstall the duplicate, then restart the app that lists both entries.

### Can I use a phone as the source feed for the virtual camera?

Yes. Connect the phone in USB tethering or screen mirroring mode and select it as a camera source in the Camera pane. Frame rate caps in the same pane keep the feed usable over USB 2.

### Where are my preset and background files stored?

Presets live under the Xsplit Vcam Premium folder in Documents, and backgrounds stay in the location you picked when you added them. Moving a background file breaks the reference until it is relinked.

### Does background removal work without a green screen?

It runs on the GPU without a physical backdrop, though accuracy depends on lighting and contrast between subject and background. The Threshold slider in Effects > Background adjusts how aggressively the mask is cut.

## Notes

Xsplit and Vcam are trademarks of SplitmediaLabs Limited. Xsplit Vcam Premium is distributed by SplitmediaLabs; this page references that vendor's product and does not claim affiliation with it. Feature names, version numbers, and settings paths reflect the releases listed above.

<!-- m:d5a3c5f30d -->

