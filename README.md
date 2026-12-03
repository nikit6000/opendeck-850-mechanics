# OpenDeck 850 — Mechanics

Open mechanical design files for **OpenDeck 850**, a community modification that adds a
tilted touchscreen display and a browse encoder to the **Pioneer DJ CDJ-850**.

This repository contains the 3D models for the mod: the main deck assembly, the display
housing, an experimental browser housing, and reference models of the third-party
electronics the mechanics are built around.

> [!WARNING]
> **Work in progress.** This project is under active development. Geometry, dimensions,
> tolerances, and file layout **may change at any time without notice**. The models here
> are **not yet validated** for printing or production — treat everything as a preview.
> Use at your own risk.

<div align="center">
  <img src="renders/assembly.png" alt="OpenDeck 850 deck assembly" width="760">
  <br>
  <sub><i>850x-deck-assy — full deck assembly (faceplate, jog-wheel cutout and 15° display housing)</i></sub>
</div>

---

## Overview

OpenDeck 850 replaces the upper section of the CDJ-850 with a redesigned faceplate that
carries a **9" touchscreen** mounted at a **15° tilt**, plus a dedicated browse
rotary encoder. The parts in this repo are the mechanical side of that mod.

| Folder | Part | Description |
| --- | --- | --- |
| `deck-assy/` | `850x-deck-assy` | Full deck assembly — the hero model combining the faceplate, display housing and hardware. |
| `display-housing/` | `850x-lcd-top-15-deg` | Upper half of the 15° display housing. |
| `display-housing/` | `850x-lcd-bottom-15-deg` | Lower half of the 15° display housing. |
| `ai-generated/browser-housing/` | `850x-browser-housing` | Experimental, AI-generated browse-encoder housing concept. |
| `third-party/` | `waveshare-9-touch-b`, `YSD5019`, `DSG1079` | Reference models of the mounted electronics (see note below). |

## File formats

The native source files are **KOMPAS-3D** (ASCON) models — `.m3d` for parts and `.a3d` for
assemblies. Each model is also exported to neutral **STEP (AP203)** so it can be opened in
any CAD package:

```
<part>/
├── <name>.m3d            # KOMPAS-3D native part
└── step/<name>.stp       # STEP AP203 export
```

The renders in [`renders/`](renders/) are generated from the STEP exports with
[f3d](https://f3d.app).

## Third-party models

The files under `third-party/` are reference geometry for the off-the-shelf electronics the
mod is designed around (e.g. the Waveshare 9" touch display). They are included only to make
fit and placement reproducible, and remain the property of their respective owners. They are
**not** covered by this repository's license.

## License

The original mechanical designs in this repository are released under the
**GNU Lesser General Public License v2.1** — see [`LICENSE`](LICENSE). Third-party reference
models are excluded, as noted above.

## Disclaimer

This is an unofficial, community project and is **not affiliated with, endorsed by, or
supported by Pioneer DJ / AlphaTheta**. "CDJ" and "Pioneer DJ" are trademarks of their
respective owners and are used here only to describe compatibility. Modifying your
equipment may void its warranty and is done entirely at your own risk.
