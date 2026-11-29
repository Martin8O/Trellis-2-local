<h1 align="center">Trellis 2</h1>

<p align="center">
  <b>One photo in, a textured 3D model and a print-ready STL out. Locally, on one consumer GPU.</b><br>
  A private tool built around Microsoft's
  <a href="https://github.com/microsoft/TRELLIS.2">TRELLIS.2</a> image-to-3D model.
</p>

<p align="center">
  <img alt="Windows 11 + WSL2" src="https://img.shields.io/badge/Windows%2011-WSL2-0078D4">
  <img alt="NVIDIA RTX 50-series" src="https://img.shields.io/badge/GPU-RTX%2050--series%2C%2012%20GB-76B900">
  <img alt="Offline" src="https://img.shields.io/badge/runs-offline-555">
  <img alt="Closed source" src="https://img.shields.io/badge/source-closed-lightgrey">
</p>

<p align="center">
  <img src="docs/media/hero.webp" width="100%" alt="Four example photos and the 3D models made from them, turning">
</p>

> **This page is a showcase.** Trellis 2 is a tool I built for my own work. The source code is not public; this
> page shows what it does and what it makes.

Trellis 2 runs the TRELLIS.2 model on a single NVIDIA RTX 50-series card with 12 GB, and adds what the research
code does not have:

- 🖥️ **a one-page web interface**
- 📊 **real progress**, stage by stage
- 🛟 **automatic recovery** when the card runs out of memory
- 🖨️ **a solid STL** for 3D printing
- 🗂️ **a run history**
- 🎯 **tools to choose between and repair results**

Everything runs on one computer. Nothing is uploaded, and there is no cloud service or telemetry.

## Features

- **Photo to model in minutes.** Drop in a photo of one object. The background is removed automatically, and you
  get a textured GLB and a solid STL at the print size you choose.
- **Five qualities**, from a one-minute preview to the finest detail a 12 GB card can hold.
- **Out-of-memory recovery.** If the card runs out of memory, the job repeats at the next lighter quality with the
  same seed. The app does not crash.
- **Print-ready STL.** The generated mesh is a hollow double wall. Trellis 2 rebuilds it as a closed, solid, upright,
  single-piece print mesh and checks it before offering it.
- **3 tries.** Three drafts side by side. Pick the one you like and press *Finish this one at Max*.
- **Fix a part.** Turn the model, draw a box over a broken or lumpy part, and get three new versions of just that
  part. The rest of the model stays as it was.
- **Batches.** Queue several photos, each with its own quality and number of tries, for example overnight.
  Progress survives a stop or a crash.
- **Web copy.** A small GLB (1–4 MB) for web pages.
- **Live panel.** Processor, graphics card, memory and disk activity, each with a ten-minute chart.
- **Run history** with model pictures and a restorable trash.
- **Reproducible.** Every run records its seed and full settings.

## Screenshots

<p align="center">
  <img src="docs/media/page.png" width="100%" alt="The main page: live panel, photo, settings and the finished 3D model">
</p>

<table>
  <tr>
    <td width="50%"><img src="docs/media/tries.png" alt="Three drafts side by side, each with a Finish at Max button"></td>
    <td width="50%"><img src="docs/media/fix.png" alt="Fix a part: the boxed part close up, the original and three re-made versions"></td>
  </tr>
  <tr>
    <td align="center"><b>3 tries</b>: pick the best seed, finish it at Max</td>
    <td align="center"><b>Fix a part</b>: re-make only what is inside the box</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/media/batch.png" alt="The batch card with four photos, each at Max quality"></td>
    <td width="50%"><img src="docs/media/history.png" alt="Previous runs with model pictures"></td>
  </tr>
  <tr>
    <td align="center"><b>Batch</b>: several photos, one after the other</td>
    <td align="center"><b>Previous runs</b>: every model, its seed and its files</td>
  </tr>
</table>

## Qualities

| Quality | Typical time* | Use it for |
|---|---|---|
| Preview | ~1 min | a quick look at the shape |
| **Standard** (default) | 1.5–5 min | most objects |
| Web | 1.5–6 min | models for web pages |
| High | 2–5 min | a sharper texture |
| Max | 3–10 min | the finest shape the card holds |

\* Measured on an RTX 5070.

## Credits

The 3D model is [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) by Microsoft (MIT). The image encoder is Meta's
DINOv3 (Built with DINOv3). The example photos in the pictures above come from the TRELLIS.2 repository, and the
models were made from them with this tool. Trellis 2 is an independent project. It is not affiliated with or
endorsed by Microsoft or Meta.

© Martin8O. All rights reserved. The pictures on this page may not be reused without permission.

<p align="center"><sub>Made by <a href="https://github.com/Martin8O">Martin8O</a> · <a href="https://svobodamartin.dev">svobodamartin.dev</a></sub></p>
