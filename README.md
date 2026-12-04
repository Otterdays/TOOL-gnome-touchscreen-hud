# Touchscreen HUD

A planned GNOME Shell extension that puts a touch-first layer over the desktop on a 2-in-1 laptop: an always-on-top overlay, a touch app launcher, and helpers that make GNOME easier to use by finger.

"Touchscreen HUD" is a working name.

## Status

- **Design stage. There is no code yet**, so there is nothing to install or run.
- The design doc is a draft (v0.1), with requirements confirmed on 2026-12-03: [docs/design-doc.md](docs/design-doc.md).
- GNOME Shell 51 API, D-Bus and settings-key names in the design are **not yet verified**.

## Planned features

- **Touch HUD:** an overlay that does not steal focus, with clicks passing through outside it.
- **Quick actions:** screenshot, volume, brightness, media, lock, on-screen keyboard and similar.
- **App launcher:** pinned favorites, search, launch-or-focus, custom command tiles.
- **Window controls:** switch, close, maximize, tile, move between workspaces.
- **Ambient info:** clock, battery, network, volume, notification count.
- **Custom tiles:** user-defined app, command, D-Bus or URL actions.
- **Touch comfort:** tablet-mode awareness, larger text and scaling, on-screen keyboard options. Each is toggleable and reversible.

### Design rules

- Touch targets of at least 44 px (logical), with no hover-only controls.
- A keyboard fallback for every action.
- No root, no network access, no telemetry, no global input capture.
- Palm rejection stays with libinput.

## Install and usage

Not available yet.

### Target environment

| Item | Target |
| --- | --- |
| Machine | Lenovo Yoga 7 16IAP7 (convertible) |
| OS | Ubuntu 26.10 |
| Desktop | GNOME Shell 51 on Wayland |
| Display | 2560x1600 at 1.25 scale |
| Input | Wacom multitouch and pen, hinge tablet-mode switch |

Other distributions, desktops and X11 are out of scope for the first version.

### Development prerequisites

- The target environment above.
- `gjs` and the `gnome-extensions` command.

Check the installed versions:

```bash
gnome-shell --version
```

```bash
gjs --version
```

Setup, build and install commands will be added with the first code.

## Roadmap

| Milestone | Scope |
| --- | --- |
| M0 | Extension skeleton, show/hide toggle, clean teardown |
| M1 | HUD layout, invoke/dismiss, theming, accessibility baseline |
| M2 | Quick system actions |
| M3 | App launcher |
| M4 | Window controls |
| M5 | Notifications and status info |
| M6 | Custom tiles and preferences |
| M7 | Touch improvements and tablet mode |
| M8 | Polish: accessibility, performance, portrait layout |
| M9 | Packaging and user docs |

**First target:** M0, M1, a screenshot action and one app-launch tile, working by touch in tablet mode.

**Next step:** verify the GNOME Shell 51 APIs listed under "Open questions" in the design doc.

## Technical details

### Architecture (planned)

- A single GNOME Shell extension; no separate daemon or app window.
- The overlay is a shell-level actor, because a standalone Wayland app cannot force itself to stay on top in GNOME.
- Input is captured only inside the HUD's own rectangles.
- `disable()` removes all actors, signals and timers, and restores changed system settings.

### Stack (planned)

- JavaScript (GJS, ES modules)
- St and Clutter for the in-shell UI
- GTK4 and libadwaita for preferences
- Gio, GSettings and D-Bus for system integration
- Configuration in GSettings, plus JSON for custom tiles in `~/.config/touchscreen-hud/`
- Packaging with `gnome-extensions pack`

### File layout

```text
.
├── .gitignore
├── README.md
└── docs/
    └── design-doc.md   # requirements, UX, architecture, open questions
```
