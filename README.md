<h1 align="center">E On Vue Infinite - GPU Scene Rendering on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2563eb?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>E On Vue Infinite - GPU scene rendering, multi-camera workflows, lighting tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="E On Vue Infinite on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>
​
<p align="center">
  <a href="https://iyer229.github.io/e-on-vue-infinite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added per-camera exposure override in the Multi-Camera panel so each view in a four-camera split renders with independent lighting response.
* Improved GPU viewport acceleration on multi-monitor setups, cutting frame latency by roughly 18 percent on scenes above 200k polygons.
* Fixed a crash when saving scenes that reference atmosphere presets from the Lighting library twice in one session.
* Removed the deprecated Legacy Render Queue menu entry; batch jobs now run exclusively through the Scene Scheduler panel.
* Updated the bundled GPU driver compatibility check to recognize Windows 11 24H2 display adapter revisions.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-08-11 | Per-camera exposure override, viewport latency reduction, scheduler cleanup |
| 2026.2 | 2026-05-27 | Volumetric fog layers, keyframe easing curves, scene recovery on crash |
| 2026.1 | 2026-02-14 | Multi-camera split presets, GPU memory pool rewrite, new atmosphere presets |
| 2025.4.2 | 2025-11-19 | Fixed panorama export orientation, faster texture streaming, dialogue scaling fix |
| 2025.4.1 | 2025-09-03 | Lighting rig duplication, batch scheduler retries, color picker accuracy fix |

## Core features

* Renders scenes on the GPU with multi-threaded draw submission across up to four viewports.
* Switches between up to eight named cameras in the Multi-Camera panel without reloading geometry.
* Applies lighting rigs from the Lighting library, including sun, sky, and area light sets.
* Exports stills to PNG, TIFF, and EXR through the Render Still dialog.
* Queues animation frames in the Scene Scheduler for unattended batch output.
* Stores atmosphere and fog settings as reusable presets in the Environment panel.
* Keeps the previous scene state in memory so unsaved work survives an unexpected exit.

## Migration from previous versions

Version 2026 files use a new packed `.vuescene` container instead of the older `.vue` plus sidecar folder layout. Existing `.vue` scenes still open, but saving them writes the new format. Custom keyboard mappings and the Render Still output directory moved from the application folder to `%APPDATA%\EOnVueInfinite\`, so portable copies of old settings will not be picked up automatically.

Before upgrading, export your keyboard mappings from Preferences and copy your custom presets folder to a separate location. After installing 2026.3, use Preferences > Import Settings to bring in exported mappings, then point the Environment panel's preset browser at your copied folder. Scenes saved by 2025.4.x remain editable, but re-render a few frames to confirm lighting values carry over inside the new atmosphere system.
​
## FAQ

### Which scene file formats does E On Vue Infinite open?

The application opens `.vue` files from 2025.4 and earlier, plus the packed `.vuescene` container introduced in 2026. Imports from OBJ and FBX bring in geometry and camera positions, while lighting rigs must be reassigned from the Lighting library.

### Can several cameras render at the same time?
​
Yes. The Multi-Camera panel lets you enable up to four active views and render them either sequentially or in a single split-output pass. Per-camera exposure and output resolution are set individually in each camera's settings tab.

### Where are batch render jobs stored?

Scene Scheduler jobs live in `%APPDATA%\EOnVueInfinite\Jobs\` as small descriptor files that reference the source scene. Deleting a job descriptor does not touch the scene or its output folder.

### Why did my old keyboard layout disappear after upgrading?

Version 2026 relocated preferences to `%APPDATA%\EOnVueInfinite\`. Re-import the mapping file you exported before upgrading through Preferences > Import Settings, and the shortcuts return as they were.

## Notes

E On is a trademark of E On Software. Windows and DirectX are trademarks of Microsoft Corporation. GPU vendor names and driver references belong to their respective owners.

<!-- m:960d72b08e -->
