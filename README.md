<h1 align="center">Antares Mutator - Spectral Audio Mutation Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7e57c2?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Antares Mutator - spectral freezing, buffer shuffling, grain scattering, MIDI-triggered transforms</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Antares Mutator on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://tyler8999.github.io/antares-mutator/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Antares Mutator is a desktop audio mutation plugin built around spectral freezing and buffer shuffling.
* Load a sample, set a freeze point, then scatter grains to reshape the source.
* After you press Mutate, the processed buffer renders in place and is ready to audition.

## First 3 clicks

1. Click **File > Load Sample** and pick a WAV or AIFF file from your library.
2. Drag the **Freeze** marker on the spectral display to the moment you want held.
3. Click **Mutate** to render the transform, then press **Space** to audition the result.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New mutation session |
| Ctrl+O | Load sample file |
| Ctrl+S | Save current preset |
| Ctrl+Shift+S | Save mutated buffer as WAV |
| Space | Play or stop audition |
| F5 | Render mutation |
| F6 | Toggle spectral freeze |
| F7 | Enable buffer shuffle mode |
| F8 | Arm MIDI trigger listen |
| Ctrl+Z | Undo last transform |

## Next steps

* **Map MIDI triggers** - assign a controller note to each transform slot for live performance.
* **Build a preset bank** - save your favorite freeze and scatter settings as reusable presets.
* **Chain into your DAW** - route the plugin output into a track insert for real-time processing.

## FAQ

### How does spectral freezing differ from a standard hold?

Freezing captures the current spectral frame and sustains it indefinitely while the grain engine keeps reading from that frozen snapshot.

### Can I trigger mutations from a MIDI keyboard?

Yes. Arm the MIDI listen mode with F8, then assign notes to individual transform slots in the trigger panel.
​
### What happens to my original sample when I mutate?

The source file stays untouched. Mutations render to a separate buffer you can save or discard.

## Notes
​
Antares and Mutator are trademarks of their respective owners. Windows is a trademark of Microsoft Corporation. This page is an independent reference for the Windows desktop release.

<!-- m:47e7208392 -->

