# Touchscreen HUD — Design Doc

**Working name:** Touchscreen HUD (repo dir `touchscreen-improvement-app`; renameable)
**Status:** Draft v0.1 — requirements confirmed with the user on 2026-12-03
**Last updated:** 2026-12-03

## Summary

A personal touchscreen utility for a **Lenovo Yoga 7 16IAP7 convertible** running **Ubuntu 26.10 / GNOME Shell 51 on Wayland**. It combines three things into one app:

1. **Touch HUD** — an always-on-top, touch-friendly overlay ("slick UI") floating over other apps.
2. **Touch launcher** — pinned apps, shortcuts, custom commands, big touch targets.
3. **Touchscreen improver** — system-level helpers that make the whole desktop more touch-friendly.

Chosen implementation: a **GNOME Shell extension (GJS, ECMAScript modules)**. On GNOME Wayland, a shell extension is the only reliable way to draw an always-on-top, non-focus-stealing overlay and to reach window-management, notification, screenshot, and input APIs. It needs no root, no X11, and no external daemon.

**Platform facts on this machine — verified 2026-12-03** (not assumed):

| Fact | Value | How verified |
|---|---|---|
| OS | Ubuntu 26.10 ("Stonking Stingray"), Linux 7.3.0-11-generic x86_64 | `/etc/os-release`, `uname -a` |
| Session | Wayland (`XDG_SESSION_TYPE=wayland`), `WAYLAND_DISPLAY=wayland-0` | env |
| Desktop | GNOME, `XDG_CURRENT_DESKTOP=ubuntu:GNOME`, session `ubuntu` | env |
| GNOME Shell | 51.0; `gjs` 1.90.0; `gnome-extensions` CLI present | `gnome-shell --version`, `gjs --version`, `which` |
| Machine | Lenovo Yoga 7 16IAP7 (2-in-1 convertible; "Ideapad extra buttons", hinge switch) | kernel input list; vault note [[Laptop fingerprint reader (Goodix 55b4)]] |
| Touchscreen | **Wacom Pen and multitouch sensor** — separate `Finger` (multitouch) + `Pen` (stylus) kernel devices, i2c | `/sys/class/input/input*/name` |
| Tablet mode | "Lenovo Yoga Tablet Mode Control switch" kernel switch exists | `/sys/class/input/input*/name` |
| Touchpad | ELAN06FA `04F3:3202` (Mouse + Touchpad), independent of touchscreen | `/sys/class/input/input*/name` |
| Panel | eDP-1, BOE `0x0adf`, **2560x1600 @ 60 Hz VRR**, currently **scale 1.25** | `org.gnome.Mutter.DisplayConfig.GetCurrentState` |
| Docs connector | none in this environment; docs are plain Markdown | checked |

**Marked inference, not verified here:** exact per-version GNOME Shell 51 extension APIs, exact GSettings keys for touchscreen/tablet-mode/on-screen-keyboard, exact D-Bus names for screenshot/volume/brightness services. These must be confirmed against GNOME Shell 51 sources/docs during implementation (see Open questions). Nothing below fabricates a precise API signature.

## Problem

GNOME's touch support works, but general-purpose apps are designed mouse/keyboard-first: small hit targets, hover-only affordances, right-click menus, scroll wheels, no persistent quick actions, no tablet-mode adaptations. The user wants a **touch-first layer** on top of everything: one slick always-on-top surface with big targets, one-tap system actions, app launching, window control, and ambient info — plus helpers to make the rest of the desktop more touch-friendly — without fighting Wayland's restrictions.

## Goals

- **Any core action reachable in ≤2 taps** from the HUD.
- **One-tap invocation** of the HUD from anywhere (edge gesture / button); one-tap dismiss.
- **Touch targets ≥ 44 px logical** (scaled; bigger on the 16" 2560x1600 panel); no hover-only UI.
- **Never break normal use:** no fullscreen input capture; HUD input region only covers HUD pixels; keyboard + mouse keep working; palm rejection (libinput) untouched.
- **Low overhead:** ~0 CPU idle, no per-frame work when hidden, 60 fps animations on the panel.
- **Reversible:** extension can be disabled; applies no permanent system changes without an explicit user toggle; no root.
- **Extensible:** user-defined tiles/shortcuts; configurable layout.
- **Accessible:** keyboard fallback, high contrast, scalable, no color-only signaling, screen-reader-friendly labels.

## Non-goals

- Not a tiling window manager replacement (only light window controls).
- Not an on-screen keyboard (use GNOME's built-in OSK; we can toggle it).
- Not a gesture-recognition engine replacing libinput (we consume what GNOME delivers; custom gestures are additive and disable-able).
- Not a standalone X11 app; not multi-distro packaging in v1 (GNOME Shell on Wayland only).
- Not collecting telemetry; no network access required; no secrets stored.
- Not modifying GNOME Shell itself; extension only.

## Users & scenarios

Single user (this machine), comfortable with Linux; uses the laptop in **laptop mode** and **tablet mode** (Yoga hinge), with and without the stylus.

1. **One-handed quick action** (tablet mode, other hand busy): swipe edge → tap screenshot / volume / mute → HUD closes.
2. **Touch app switching** (tablet mode): open HUD → pinned apps grid → tap app; or window list → tap window.
3. **Tidy windows by touch**: open HUD → tile current window left/right, maximize, move to workspace, close.
4. **Ambient glance**: clock, battery, Wi-Fi/volume status, notifications count visible without opening anything (optional compact strip).
5. **Palm/accidental-touch safe**: resting hand on screen never triggers HUD actions; typing then touching screen doesn't misfire.
6. **Touch-comfort setup**: one switch to enlarge text/UI, enable OSK, bigger scroll, etc.
7. **Custom tile**: user adds a tile running a shell command / D-Bus call / app.

## Requirements

### Functional requirements

**FR-HUD — overlay**
- FR-H1: Persistent, always-on-top, non-focus-stealing overlay actor; visible on all workspaces; correct on scaled (1.25x) and VRR displays; correct in laptop + tablet orientation.
- FR-H2: Invocable by edge swipe, hot corner, keyboard shortcut, and a persistent floating button; dismissible by tap-outside, swipe back, Escape (keyboard), or re-tap.
- FR-H3: Transparent/click-through outside HUD bounds (input region restricted to HUD rects); never swallows input meant for apps below.
- FR-H4: Optional compact always-visible strip mode (ambient info) distinct from full HUD panel mode.

**FR-QA — quick system actions** (FR-QA1…): screenshot (area/screen/window), screencast toggle, volume up/down/mute, output device, brightness up/down, mic mute, media play/pause/next/prev, lock screen, suspend, log out, power menu, night light, Do-not-disturb, Bluetooth, Wi-Fi toggle, on-screen keyboard toggle, orientation lock, rotate, open settings. All dispatched via GNOME/D-Bus APIs where possible (see Architecture); no shelling out unless no API exists.

**FR-LAUNCH — app launcher:** pinned favorites grid; all-apps search; recent; custom command tiles; launch-or-focus (raise existing window if app already running). Uses GNOME's app database; honors `.desktop` files.

**FR-WIN — window controls:** current-window maximize/restore, minimize, close, fullscreen, move to workspace ←/→, switch workspace, switch window (task list), tile left/right/top/bottom/corners ("slick" basic tiling), center. Touch lists of open windows with large previews where feasible.

**FR-NOTIF — notifications & info:** clock, date, battery %, charging, Wi-Fi/BT state, volume, brightness, unread notification count; notification center access; tap notification to open source app (where supported). No notification *scraping* beyond what GNOME Shell exposes in-process.

**FR-WIDGET — custom widgets:** user-defined tiles (label + icon + action: app / command / D-Bus / open-URL); stored in user config; editable via the extension **preferences** UI; schema-validated; no arbitrary code injection from config files (commands run as the user, explicitly configured by the user).

**FR-TOUCH — touchscreen improvements** (the "combination" part; each individually toggleable, reversible):
- FR-T1: Apply comfortable scaling / text scaling; bigger fonts; high contrast (dconf keys; restore on disable).
- FR-T2: Offer/enable on-screen keyboard; tablet-mode-aware (auto-show in tablet mode if user opts in).
- FR-T3: Tablet-mode awareness: react to hinge switch (auto-hide HUD chrome, adjust layout, inhibit accidental keyboard, etc.); expose current mode in UI.
- FR-T4: Accidental-touch protection on our own UI (see Palm rejection); never reduce libinput palm rejection.
- FR-T5: Big-targets hints; optional "touch ripple" feedback; optional haptics **none available** (no vibration motor assumed; verify).
- FR-T6 (stretch): custom touch gestures (edge swipes, multi-finger) mapped to actions; clearly documented conflicts with GNOME built-ins; disable-able.

**FR-CFG — configuration:** GSettings schema + human-readable JSON for widgets; import/export; sane defaults; per-widget visibility; layout (grid/free); theming (light/dark/system).

### Non-functional requirements

- **NFR-PERF:** idle CPU ~0 when hidden; HUD show/hide animation ≤150 ms; no leaks; no timers when hidden.
- **NFR-WAYLAND:** no assumption of X11; no global input snooping; respect compositor; use GNOME in-process APIs; degrade gracefully.
- **NFR-ROBUST:** no crashes of GNOME Shell; all D-Bus calls async + error-handled; feature-detect APIs per GNOME version; extension `disable()` fully removes actors, signals, timers, D-Bus names.
- **NFR-SEC:** no root; no secrets read/stored; commands user-configured; no network; respect sandbox; no keylogging; touch data never leaves the machine.
- **NFR-A11Y:** keyboard operable, screen-reader labels, focus management, contrast, respects reduced-motion, works with `screen-keyboard-enabled`, text-scaling-friendly.
- **NFR-UX:** 60 fps on this panel; readable at 1.25x scale on 2560x1600; works in portrait (tablet mode) and landscape; RTL not required v1.
- **NFR-PACK:** ships as a standard GNOME extension (`metadata.json`, UUID, supported-shell-versions), packable with `gnome-extensions pack`, installable per-user.

### Constraints

- GNOME Shell 51 extension APIs (GJS/ESM); cannot force always-on-top or global overlay from a *standalone* Wayland app — hence shell extension.
- Wayland security model: no reading other apps' input; no global grab; compositor owns stacking; apps can't force-focus reliably.
- libinput owns palm rejection / touch handling; we consume events, don't reimplement low-level rejection.
- Single-user personal tool; Ubuntu GNOME Wayland target; no Windows/macOS.
- No docs connector; docs are Markdown.

## Platform

**Target:** GNOME Shell 51.0, Wayland, `ubuntu:GNOME`, Ubuntu 26.10, **Lenovo Yoga 7 16IAP7**, BOE 2560x1600@60 VRR panel, scale 1.25, **Wacom multitouch + pen**, hinge tablet-mode switch, no assumed vibration motor.

**Implications:**
- **Wayland + GNOME:** overlay must live *inside* GNOME Shell. `gtk4-layer-shell`/`wlr-layer-shell` are **not** available on stock GNOME. (Verified session is Wayland; GNOME Shell version verified; layer-shell absence is inference from stock GNOME, confirm at impl.)
- **HiDPI 1.25x:** design in logical pixels; verify target sizes render ≥44 px physical; test at 1.0/1.25/2.0.
- **Portrait tablet mode:** responsive layout required; orientation changes via monitor `notify::geometry`.
- **Touch + pen + touchpad coexist:** don't confuse pen events with finger; don't hijack touchpad; palm rejection is libinput's job.
- **Wacom sensor:** multitouch + stylus are separate devices; stylus "eraser"/"barrel" events exist; we can ignore pen unless adding pen features (non-goal v1).

## UX & interaction design

### Touch targets & hit areas
- Minimum **44x44 px logical** (aim 48), spacing ≥8 px; larger on primary actions; verify at 1.25x on the real panel.
- No hover-only reveals; press = immediate visual feedback (ripple/scale) within 100 ms; cancellable by moving finger off + release (standard touch semantics).
- Slop/lop tolerance so small finger wobble doesn't cancel; ignore tiny accidental taps on dense areas.
- Keep interactive elements away from screen edges reserved by GNOME (top bar, hot corners) and from the very screen edge where palm rests; provide generous padding.
- Respect safe areas; keep HUD readable in portrait + landscape.

### Gestures
Consume GNOME/Clutter touch; **additive only**, each disable-able; document conflicts with GNOME built-ins (e.g., GNOME's own 3-finger workspace swipe, edge gestures).

- **Tap** = activate; **long-press** = context menu / drag-handle; **double-tap** = secondary (where safe).
- **Swipe** edge → invoke/dismiss HUD; swipe tile → action (e.g., swipe notification to dismiss; swipe window tile to tile).
- **Pan/drag** to move custom tiles (edit mode) / reorder.
- **Pinch** only inside our widgets (not global; GNOME owns global pinch).
- **2-finger** scroll inside HUD lists.
- **Cancellation:** `touch-cancel`, drag-off, palm → never fire.
- **No accidental activation while typing:** suppress HUD gestures briefly after keyboard activity; require intentional edge handle.

### Modes & states
- **Hidden** (nothing drawn) ↔ **Peek/strip** (ambient) ↔ **HUD open** ↔ **Edit mode** (arrange widgets) ↔ **Preferences** (GTK Adwaita).
- **Laptop mode** vs **Tablet mode** (hinge): adapt layout, target sizes, chrome; don't block OSK.
- Theme: system/light/dark; reduced-motion; high-contrast.

### Palm rejection & accidental-touch protection
- **Rely on libinput** for hardware palm rejection; never disable it; verify we don't interfere.
- On our UI: ignore touches that begin in palm-sized regions at screen edges; require tap *down+up* inside target (no activation on press alone); support cancel; debounce; `touch-cancel` handling.
- While user types, suppress accidental HUD invocation; ignore secondary touches while a drag is active; cap concurrent touch sequences we act on.
- Pen vs finger: don't treat stylus as palm trigger; stylus not required v1.

## Architecture

### Overlay model (GNOME Shell extension)
- `extension.js`: `export default class TouchscreenHud extends Extension`; `enable()` builds UI + connects signals; `disable()` fully tears down (remove actors, disconnect, destroy, cancel async). No leftovers.
- UI built with **St** (Shell Toolkit) widgets on **Clutter** actors; added to GNOME Shell's top **overlay/ui group**; raised above windows; `set_child_above_sibling`; reactive; **input region** limited to HUD rects so clicks pass through elsewhere; `visible=false` + no timers when hidden.
- A **single shell-level actor** (not a separate app window) → true always-on-top on Wayland, no focus theft.
- **Styling** via St stylesheets (CSS-like); theming tokens.
- No second process; everything in-shell. (Optional later: separate prefs process, which GNOME already does.)

### Input handling
- Use Clutter touch events (`touch-event`, button-press/release fallback); per-sequence tracking; gesture detection in our own lightweight recognizer for HUD-local gestures only (don't reimplement system palm rejection); `Clutter` gesture actions where stable on Shell 51 (verify).
- Keyboard fallback events for all actions; focus management on open/close; Escape to dismiss.
- Never grab global input; only act on events delivered to our actors.

### System integration (verify exact names on Shell 51; no fabricated signatures)
Prefer in-process GNOME APIs, then session D-Bus, async + error-handled; feature-detect.

- **Windows/workspaces:** `global.display`, `Meta.Window`, `Meta.WorkspaceManager`, `Shell.WindowTracker`, `Shell.AppSystem`; window list, focus, raise, move, tile, workspace ops, app launch-or-focus. (Exact method names per Shell 51 to verify.)
- **Apps:** `Shell.AppSystem` / `Gio.AppInfo` launch; `.desktop` DB; search.
- **Notifications:** in-process `Main.messageTray` / `Shell` notification APIs; read-only consumption.
- **Screenshot/screencast:** `org.gnome.Shell.Screenshot` (and Screencast) D-Bus or in-process `Shell.Screenshot`; fall back to `gdbus`.
- **Volume/audio:** session D-Bus to PipeWire/WirePlumber or GNOME SettingsDaemon; else `wpctl`/`pactl` fallback (verify service names). Media keys via `Meta`/`Shell` or `org.mpris.MediaPlayer2` (verify).
- **Brightness:** GNOME SettingsDaemon power D-Bus or `org.freedesktop.login1`; `brightnessctl` fallback (verify).
- **Power/session:** `org.gnome.SessionManager`, `org.freedesktop.login1`, `Meta`; lock via `org.gnome.ScreenSaver` (verify).
- **Settings comfort:** `Gio.Settings`/dconf keys (`org.gnome.desktop.interface`, `...a11y`, `...peripherals`, `...touchscreen`, tablet-mode, OSK keys) — **exact keys to verify on Shell 51**; snapshot + restore user's originals on disable.
- **Tablet mode:** read GNOME's tablet-mode state / kernel hinge switch; verify GNOME 51 API; else observe the `Lenovo Yoga Tablet Mode Control switch` via udev/`/sys`; feature-detect.
- **OSK:** toggle built-in on-screen keyboard via supported API/GSettings; don't ship own keyboard v1.

### Configuration & storage
- **GSettings schema** for app/HUD options; **JSON** for custom widget list (`~/.config/touchscreen-hud/`, no secrets); GNOME prefs UI (`prefs.js`, GTK4/Adwaita); import/export; schema-validated; defaults; migration version field. Honor `XDG_CONFIG_HOME`. No root writes; per-user install to `~/.local/share/gnome-shell/extensions/<uuid>`.

### Permissions & security
- No root; no network; no reading other apps' data; no keylogging; commands user-configured; secrets never stored; async D-Bus; graceful degradation if a service is absent; never crash Shell.

## Tech stack

- **Language:** JavaScript (GJS, ESM, GNOME Shell 51 `Extension` API). TypeScript optional later (compiled to JS) — decide at impl.
- **UI:** **St** + **Clutter** (in-shell); **GTK4 + libadwaita** for `prefs.js`.
- **System:** **Gio**, **Gio.Settings/dconf**, **D-Bus** (`Gio.DBus*`, session bus), `Meta`, `Shell`, `Main` GNOME Shell modules.
- **Platform:** GNOME Shell 51 on Wayland; **libinput** underneath (palm rejection); kernel Wacom sensor; hinge switch.
- **Packaging:** GNOME extension UUID; `gnome-extensions pack`; `metadata.json` `shell-version`. No runtime deps beyond GNOME Shell + GJS.
- **Dev:** `gnome-extensions` CLI, `gjs`, ESLint; `journalctl`/`G_MESSAGES_DEBUG`; Looking Glass (`Alt+F2` `lg`); nested Shell for testing; `dbus-monitor`. (Confirm current GNOME 51 tooling at impl.)
- **No fabricated APIs:** verify every St/Clutter/Meta/Shell/D-Bus name against GNOME Shell 51 source before use.

## Accessibility

Keyboard parity for all actions; focus ring + focus order; screen-reader labels (`accessible-name`); live regions for status; contrast; scalable sizes; respect `screen-keyboard-enabled`, text-scaling, high-contrast, reduced-motion; no color-only meaning; target size; touch-cancel safe; announce mode changes. 

## Privacy

No telemetry, no network, no secrets, no reading other apps' content, no global input capture; user-configured commands only; config stored per-user in plain readable files; restore system settings on disable; document any dconf changes explicitly.

## Milestones & roadmap

- **M0 — Skeleton + toggle:** minimal extension; enable/disable; empty HUD actor on overlay group; input-region passthrough; keyboard toggle; clean teardown; package + install locally; verified on Shell 51 Wayland, laptop + tablet, scale 1.25.
- **M1 — HUD shell:** invoke/dismiss; layout (responsive grid); theming; animations; strip mode; reduced-motion; keyboard fallback. **(a11y baseline)**
- **M2 — Quick actions:** verified D-Bus/Gio backends for system actions (start with screenshot, volume, mute, brightness, lock, OSK, DND, media); error handling.
- **M3 — App launcher:** favorites, all-apps, search, launch-or-focus.
- **M4 — Window controls:** list, focus, close, max/restore, tile, workspace ops.
- **M5 — Notifications & info:** status strip; notification access; clock/battery/network/volume.
- **M6 — Custom widgets + config:** GSettings + JSON; prefs UI; import/export; command/DBus/URL tiles.
- **M7 — Touch improvements:** tablet-mode awareness; comfort scaling toggles (snapshot/restore); OSK integration; accidental-touch hardening; optional custom gestures. **(FR-T*)**
- **M8 — Polish:** a11y audit; perf/idle audit; portrait; theming; reduced-motion; robustness; version gating.
- **M9 — Package & docs:** `gnome-extensions pack`; README; user guide; decision notes. (Full i18n deferred.)

Cut line for a **vertical slice**: M0 + M1 + one action from M2 (screenshot) + one app-launch tile, end-to-end on this machine, touch + tablet mode, before breadth.

## Open questions

1. **Product name** — working name "Touchscreen HUD"; rename anytime (dir already `touchscreen-improvement-app`).
2. **GNOME Shell 51 exact APIs** — confirm `Extension`/`ExtensionPreferences`, `Main.layoutManager` overlay group, `set_input_region`, touch signals, `Clutter` gesture classes, `Meta` window/tile + tablet-mode APIs, `Shell.Screenshot`, screencast, `Main.messageTray`, `Shell.AppSystem`. **No signatures asserted in this doc until verified.**
3. **D-Bus names/keys** — verify screenshot, screencast, ScreenSaver, SessionManager, SettingsDaemon power/audio, login1, `org.mpris`, exact `org.gnome.desktop.*` keys incl. touchscreen/tablet-mode/OSK on Ubuntu 26.10 GNOME 51. Verify `brightnessctl`/`wpctl` availability as fallbacks.
4. **Tablet-mode detection** on GNOME 51 (GNOME API vs kernel hinge switch vs udev).
5. **OSK control** supported method on GNOME 51.
6. **Palm-rejection verification** — how to test we don't interfere; confirm current libinput settings untouched.
7. **Haptics** — assume none; verify no vibration motor.
8. **Tiling API stability** in GNOME 51 (`Meta` tiling / `Shell` helpers) vs implementing our own move/resize.
9. **Custom gesture conflicts** with GNOME built-ins; final mapping; default off (FR-T6 stretch).
10. **Pen support** — keep stylus non-goal v1; decide later.
11. **Packaging scope** — personal vs publish to extensions.gnome.org later.
12. **Touch-improvements scope** — pure extension vs optional companion scripts for dconf/system tweaks; keep reversible. (User chose "Combination"; GNOME extension can host it, but confirm.)
13. **TypeScript** — JS first; revisit.
14. **Docs connector** — none here; confirm whether to also publish docs elsewhere later.

## References

**Verified on this machine (2026-12-03):** outputs of `uname`, `/etc/os-release`, env `XDG_*`/`WAYLAND_DISPLAY`, `gnome-shell --version`, `gjs --version`, `which gnome-extensions`, `/sys/class/input/input*/name`, `org.gnome.Mutter.DisplayConfig.GetCurrentState`; vault note [[Laptop fingerprint reader (Goodix 55b4)]]; related suite note [[Tux Software Suite - catalog expansion]].

**External (not fetched offline; confirm at implementation):**
- GNOME Shell extension guide — https://gjs.guide/extensions/ and https://gjs.guide/
- GJS API docs — https://gjs-docs.gnome.org/
- GNOME Shell source (Shell 51) — https://gitlab.gnome.org/GNOME/gnome-shell
- GTK4 / libadwaita (prefs) — https://docs.gtk.org/gtk4/ , https://gnome.pages.gitlab.gnome.org/libadwaita/
- St / Clutter — https://gnome.pages.gitlab.gnome.org/gnome-shell/ and GJS docs
- libinput (palm rejection, touch) — https://wayland.freedesktop.org/libinput/doc/latest/
- Wayland security model — https://wayland.freedesktop.org/
- GNOME dconf keys — `gsettings list-recursively org.gnome.desktop.*` on this machine (verify)
- D-Bus inspection — `d-feet` / `busctl` / `gdbus` / `dbus-monitor` on this machine
