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
- 📸 **several photos of one object** for a truer shape
- 🔒 **kept current**, checked against published security advisories

Everything runs on one computer. Nothing is uploaded, and there is no cloud service or telemetry.

## Features

- **Photo to model in minutes.** Drop in a photo of one object. The background is removed automatically, and you
  get a textured GLB and a solid STL at the print size you choose.
- **Five qualities**, from a one-minute preview to the finest detail a 12 GB card can hold.
- **Out-of-memory recovery.** If the card runs out of memory, the job repeats at the next lighter quality with the
  same seed. The app does not crash.
- **Print-ready STL.** The generated mesh is a hollow double wall. Trellis 2 rebuilds it as a closed, solid, upright,
  single-piece print mesh and checks it before offering it.
- **Several photos of one object.** Add photos of its left and right side (and the back, if it has a free one) to
  the front photo. A second engine, [Pixal3D](https://github.com/TencentARC/Pixal3D), then builds the sides and the
  depth from what it sees instead of guessing. A statue standing against a wall works without the back.
- **3 tries.** Three drafts side by side. Pick the one you like and press *Finish this one at Max*.
- **Fix a part.** Turn the model, draw a box over a broken or lumpy part, and get three new versions of just that
  part. The rest of the model stays as it was.
- **Batches.** Queue several photos, each with its own quality and number of tries, for example overnight.
  Progress survives a stop or a crash.
- **Web copy.** A small GLB (1–4 MB) for web pages.
- **Live panel.** Processor, graphics card, memory and disk activity, each with a ten-minute chart.
- **Run history** with model pictures and a restorable trash.
- **Reproducible.** Every run records its seed and full settings.
- **Kept current.** Every library is checked against published security advisories and updated wherever a fix
  fits the GPU stack; a new release is installed only once it is a week old. Last pass: December 2026 (the web
  interface, the image and vision libraries and PyTorch).
- **No non-commercial parts.** Nothing licensed for non-commercial use only is installed or run: the generation
  code and models are under MIT, Apache-2.0 and BSD licences and Meta's DINOv3 licence, and NVIDIA's CUDA libraries
  under NVIDIA's own licences; none of them limits commercial use.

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

## Several photos, measured

How much truer does the shape get? To answer that without guessing, two real statues were taken from 3D scans,
rendered into "photos" from the front, both sides and the back, and every model made from them was compared with
the true scanned surface. The number is the share of the figure's surface (pedestal left out) that lies within 2 % of
the statue's height from the truth. Each model was made four times: the pictures show the middle one, the table the
average of all four.

<p align="center">
  <img src="docs/media/several-photos-cyril.webp" width="100%" alt="A Baroque statue of a bishop: the input photos, the true scanned shape, the model from the front photo alone and the model from front and side photos, each seen from four sides">
</p>

<p align="center">
  <img src="docs/media/several-photos-crucifix.webp" width="100%" alt="A wayside stone crucifix: the input photos, the true scanned shape, the model from the front photo alone and the model from front and side photos, each seen from four sides">
</p>

| Statue | One photo (front) | Three photos (front + sides) | Unseen back, one photo → three photos |
|---|---|---|---|
| Baroque bishop | 89 % | **98 %** | 90 % → **98 %** |
| Wayside crucifix | 80 % | **100 %** | 65 % → **100 %** |

The back photo in the top row is shown only for comparison; neither model was given it. The side photos fix the depth, so even the back comes out closer to the truth. A side photo
taken at 75° instead of square to the front lost almost nothing. With one photo only, the original engine stays
the better one, so that is what Trellis 2 uses then. These are renders, the best case; real photos with their own
light and slightly different angles do somewhat worse.

## Qualities

| Quality | Typical time* | Use it for |
|---|---|---|
| Preview | ~1 min | a quick look at the shape |
| **Standard** (default) | 1.5–5 min | most objects |
| Web | 1.5–6 min | models for web pages |
| High | 2–5 min | a sharper texture |
| Max | 3–10 min | the finest shape the card holds |

\* Measured on an RTX 5070. Models from several photos use Standard, Web or High and take about 2.5 minutes.

## Credits

The 3D model is [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) by Microsoft (MIT); models from several photos
use [Pixal3D](https://github.com/TencentARC/Pixal3D) by Tencent ARC (MIT) with the
[NAF](https://github.com/valeoai/NAF) upsampler by valeo.ai (Apache-2.0). The image encoder is Meta's DINOv3 (Built
with DINOv3). The example photos in the pictures above come from the TRELLIS.2 repository, and the
models were made from them with this tool. The two measured statues are renders of 3D scans by matousekfoto,
[St. Cyril statue](https://sketchfab.com/3d-models/st-cyril-statue-d00dfa2c73104468ae52d4bb656ea948) and
[Jesus Christ and the Cross (conservation)](https://sketchfab.com/3d-models/jesus-christ-and-the-cross-conservation-2067673ca6e54b2896146c3809c5f592),
both under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); they were rendered from four sides, and the
3D models beside them were made from those renders with this tool. Trellis 2 is an independent project. It is not
affiliated with or endorsed by Microsoft, Meta, Tencent or valeo.ai.

© Martin8O. All rights reserved for the rest of this page; the two comparison pictures may be reused under CC BY 4.0
with credit to matousekfoto (scans) and Martin8O (renders and models).

<p align="center"><sub>Made by <a href="https://github.com/Martin8O">Martin8O</a> · <a href="https://svobodamartin.dev">svobodamartin.dev</a></sub></p>
