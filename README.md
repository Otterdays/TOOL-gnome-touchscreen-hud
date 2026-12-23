<div align="center">

<img src="./assets/hero-banner.svg" alt="Touchscreen HUD — Touch-first GNOME Shell overlay banner" width="100%" />

# Touchscreen HUD

**A touch-first GNOME Shell overlay, launcher, and comfort layer for Wayland 2-in-1 convertible laptops.**

[![Status](https://img.shields.io/badge/Status-Design_v0.1-6366F1?style=for-the-badge&labelColor=0F172A)](./docs/design-doc.md)
[![GNOME Shell](https://img.shields.io/badge/GNOME_Shell-51.0-22D3EE?style=for-the-badge&labelColor=0F172A&logo=gnome&logoColor=white)](#target-environment)
[![Wayland](https://img.shields.io/badge/Display-Wayland-10B981?style=for-the-badge&labelColor=0F172A&logo=wayland&logoColor=white)](#target-environment)
[![GJS](https://img.shields.io/badge/Runtime-GJS_ESM-6366F1?style=for-the-badge&labelColor=0F172A&logo=javascript&logoColor=white)](#architecture)
[![Last Commit](https://img.shields.io/github/last-commit/Otterdays/TOOL-gnome-touchscreen-hud?style=for-the-badge&labelColor=0F172A&color=22D3EE)](https://github.com/Otterdays/TOOL-gnome-touchscreen-hud/commits/main)
[![Stars](https://img.shields.io/github/stars/Otterdays/TOOL-gnome-touchscreen-hud?style=for-the-badge&labelColor=0F172A&color=F59E0B&logo=github&logoColor=white)](https://github.com/Otterdays/TOOL-gnome-touchscreen-hud/stargazers)

<p align="center">
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#target-environment">Environment</a> &nbsp;·&nbsp;
  <a href="#roadmap">Roadmap</a> &nbsp;·&nbsp;
  <a href="#project-structure">Structure</a>
</p>

</div>

> [!IMPORTANT]
> **Design stage (`v0.1`).** There is no executable code in this repository yet — the complete specification lives in [docs/design-doc.md](./docs/design-doc.md). Exact GNOME Shell 51 API signatures, D-Bus names, and GSettings keys remain **unverified** until M0 implementation begins.

---

## Highlights

General-purpose desktop apps assume mouse and keyboard precision. **Touchscreen HUD** plans a single, reversible, in-shell layer over GNOME on Wayland so core actions stay one or two taps away.

| Capability | Planned Scope |
| :--- | :--- |
| **Non-focus-stealing HUD** | Always-on-top shell actor with click-through outside HUD bounds and an optional compact ambient strip. |
| **Quick system actions** | Screenshot, screencast, volume, brightness, mic mute, media controls, lock, night light, DND, Wi-Fi, Bluetooth, and OSK toggle. |
| **Touch app launcher** | Pinned favorites grid, all-apps search, recent apps, launch-or-focus behavior, and user-defined command tiles. |
| **Window controls** | Switch, close, maximize, minimize, fullscreen, tile left/right/top/bottom/corners, and move across workspaces. |
| **Ambient status & info** | Clock, date, battery, charging state, network, volume, brightness, and unread notification count. |
| **Touch comfort helpers** | Tablet-mode awareness (hinge switch), larger text/scaling presets, and OSK integration — each toggleable and reversible. |

### Design Guardrails

- **Touch-first ergonomics:** Logical touch targets `>= 44 px`, no hover-only affordances, and a keyboard fallback for every action.
- **Zero disruption:** Palm rejection stays with `libinput`; input capture is restricted strictly to the HUD's own rectangles.
- **Local & reversible:** No root, no network access, no telemetry, no global input capture, and clean teardown inside `disable()`.

---

## Architecture

A standalone Wayland application cannot force itself to stay above other windows in GNOME. The planned implementation is therefore a **single GNOME Shell extension** (GJS, ES modules) with no background daemon.

```mermaid
flowchart LR
    Input["Touch / Hinge / Hotkey"] --> HUD["Shell Overlay Actor (St + Clutter)"]
    HUD --> QA["Quick Actions (Gio + D-Bus)"]
    HUD --> Launch["App Launcher (.desktop + Custom Tiles)"]
    HUD --> Win["Window Controls (Mutter / Shell)"]
    Prefs["GTK4 + libadwaita Prefs"] --> Cfg["GSettings + JSON Tiles"]
    Cfg --> HUD
```

| Layer | Planned Technology |
| :--- | :--- |
| **In-shell UI** | JavaScript (GJS, ES modules), St, and Clutter |
| **Preferences UI** | GTK4 and `libadwaita` |
| **System integration** | Gio, GSettings, and async D-Bus calls |
| **User configuration** | GSettings schema + JSON custom tiles in `~/.config/touchscreen-hud/` |
| **Packaging** | `gnome-extensions pack` (per-user install) |

---

## Target Environment

Verified on the target convertible laptop (`2026-12-03`). Other distributions, desktops, and X11 are out of scope for v1.

| Component | Target Specification |
| :--- | :--- |
| **Machine** | Lenovo Yoga 7 16IAP7 (2-in-1 convertible with hinge switch) |
| **OS** | Ubuntu 26.10 (`ubuntu:GNOME`), Linux `7.3.0-11-generic` x86_64 |
| **Desktop** | GNOME Shell `51.0` on Wayland |
| **Display** | `2560x1600` @ 60 Hz VRR, scale `1.25` |
| **Input** | Wacom multitouch + pen (`Finger` and `Pen` devices), ELAN06FA touchpad |

### Development Prerequisites

Check that the GNOME Shell extension tooling is available on the target machine:

```bash
gnome-shell --version
gjs --version
which gnome-extensions
```

Setup, build, and install commands will be documented here once milestone **M0** lands.

---

## Roadmap

| Milestone | Scope |
| :--- | :--- |
| **M0** | Extension skeleton, show/hide toggle, clean teardown |
| **M1** | HUD layout, invoke/dismiss, theming, accessibility baseline |
| **M2** | Quick system actions |
| **M3** | App launcher |
| **M4** | Window controls |
| **M5** | Notifications and status info |
| **M6** | Custom tiles and preferences |
| **M7** | Touch improvements and tablet mode |
| **M8** | Polish: accessibility, performance, portrait layout |
| **M9** | Packaging and user docs |

> [!TIP]
> **First playable target:** M0 + M1 with a working screenshot action and one pinned app-launch tile usable by touch in tablet mode.

---

## Project Structure

```text
.
├── assets/
│   └── hero-banner.svg     # GitHub-safe SVG hero banner
├── docs/
│   └── design-doc.md       # Draft v0.1 requirements, UX, architecture, open questions
├── .gitignore              # Repository ignore rules
└── README.md               # Project overview and roadmap
```

---

## Documentation & License

- **Full specification:** [docs/design-doc.md](./docs/design-doc.md) — functional/non-functional requirements, hardware notes, and open GNOME Shell 51 questions.
- **License:** No license file has been added to this repository yet. All rights remain with the author unless a license is added later.

<div align="center">

<sub><a href="#touchscreen-hud">Back to top</a></sub>

</div>
