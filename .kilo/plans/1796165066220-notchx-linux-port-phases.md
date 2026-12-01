# NotchX Port to Arch Linux + niri — Implementation Plan

## Summary

NotchX is a .NET 8 WPF application for Windows 10/11. This plan ports it to Arch Linux running niri (Wayland), written in C, targeting 40–80 MB RSS. The modular architecture and settings model are preserved; every Windows platform boundary (WPF, Win32 P/Invoke, WinForms, Registry, GSMTC, WASAPI) is replaced with Linux equivalents.

**Remote repo target:** `https://github.com/femnixx/notchx-linux-port.git` (git remote operations require an implementation-capable agent; this plan does not execute them).

**Language decision:** C (POSIX + Wayland client + niri IPC + D-Bus + PipeWire). C has the least conflict with the Linux kernel and system libraries — the kernel, glibc/musl, Wayland, PipeWire, BlueZ, and udev all expose C ABIs directly.

---

## File Classification

| Path | Action | Rationale |
|------|--------|-----------|
| `Notchify.csproj` | Replace | .NET project → C build system (`meson.build`) |
| `build.ps1` | Replace | PowerShell → `build.sh` |
| `app.manifest` | Remove | Windows-only |
| `App.xaml` | Replace | WPF XAML → C entry point (`main.c`) |
| `Assets/` | Keep/adapt | Icons reusable; `.ico` → `.png`/`.svg` |
| `Core/Notch.cs` | Adapt | Service locator pattern portable; C struct + function pointers |
| `Core/Module.cs` | Keep | Platform-agnostic base class + interface |
| `Core/ModuleRegistry.cs` | Adapt | Lifecycle/ordering logic portable; C reimplementation |
| `Core/ActivityHub.cs` | Adapt | Live activities + islands logic portable; C structs |
| `Core/Settings.cs` | Adapt | JSON structure portable; path → XDG dirs |
| `Core/JsonStore.cs` | Keep | Per-feature JSON data files; update base path |
| `Core/Native.cs` | Replace | 271 lines Win32 P/Invoke → Wayland, niri IPC, D-Bus, udev, libinput |
| `Core/Observable.cs` | Adapt | `INotifyPropertyChanged` → C observer/dirty flags |
| `Core/Ui.cs` | Keep | Color helpers portable |
| `Core/ThemePresets.cs` | Keep | Color preset tables portable |
| `Core/AppInfo.cs` | Keep | Metadata portable |
| `Core/PackageInfo.cs` | Adapt | MSIX detection removed; flatpak/AppImage optional |
| `Core/ClockFormat.cs` | Keep | Time formatting portable |
| `Core/LayoutEditor.cs` | Keep | Drag-reorder logic portable |
| `Services/*` (22 files) | Replace | All Windows API calls → Linux equivalents (MPRIS, PipeWire, BlueZ, ddcutil, Wayland portals, etc.) |
| `Modules/*` (21 files) | Adapt | Module structure stays; service calls retargeted; views rebuilt in Cairo/Pango |
| `Views/*` (XAML) | Replace | WPF XAML → Cairo/Pango drawing |
| `Controls/*` | Replace | WPF controls → Cairo drawing functions |
| `Shell/*` (8 files) | Replace | WPF window/tray/palette → Wayland layer-shell + Cairo |

---

## Implementation Phases

### Phase 0 — Foundation & Build System

**Objective:** C project skeleton, build system, XDG paths.

**Tasks:**
- [ ] Replace `Notchify.csproj` with `meson.build`
- [ ] Replace `build.ps1` with `build.sh`
- [ ] Remove `app.manifest`
- [ ] Create `main.c` — Wayland display connection, event loop
- [ ] Create `config_paths.c` — XDG base directory resolution
- [ ] Create `log.c` — logging to XDG cache dir
- [ ] Adapt `Core/AppInfo.cs` → `app_info.h/.c`

**Exit criteria:**
- [ ] Project builds on Arch Linux, produces a binary
- [ ] Binary starts, connects to Wayland compositor, logs to XDG cache
- [ ] Binary exits cleanly on `SIGTERM` / `Ctrl+C`

**Dependencies:** None.

---

### Phase 1 — Core Service Locator & Module System (C)

**Objective:** Reimplement core module infrastructure in C.

**Tasks:**
- [ ] Remove `Core/Native.cs` (Win32 P/Invoke gone)
- [ ] Create `notch.h/.c` — service locator struct
- [ ] Create `module.h/.c` — `NotchModule` struct with function pointers
- [ ] Create `module_registry.h/.c` — module array, enable/disable, ordering
- [ ] Create `activity_hub.h/.c` — live activities + islands queue
- [ ] Create `settings.h/.c` — JSON parse/write to XDG config
- [ ] Create `json_store.c` — per-feature JSON in XDG data dir
- [ ] Create `observable.c` — observer/dirty-flag mechanism
- [ ] Keep: `Ui.c`, `ThemePresets.c`, `ClockFormat.c`, `LayoutEditor.c`

**Exit criteria:**
- [ ] Dummy module registers, enables/disables, lists commands
- [ ] ActivityHub upserts live activity, shows island, dismisses it
- [ ] Settings load/save round-trip to JSON

**Dependencies:** Phase 0.

---

### Phase 2 — Wayland Shell & Notch Window

**Objective:** Wayland-native notch window using `zwlr_layer_shell_v1`.

**Tasks:**
- [ ] Create `shell/app.c` + `shell/notch_window.c` — layer-shell surface, 3 states (collapsed/island/expanded)
- [ ] Create `shell/theme.c` — C color/style structs from settings JSON
- [ ] Create `shell/glass_backdrop.c` — region blur or opaque fallback
- [ ] Create `shell/wayland_display.c` — `wl_display`, `wl_registry`, `wl_compositor`, `zwlr_layer_shell_v1`
- [ ] Create `shell/input.c` — pointer/keyboard via `wl_pointer`, `wl_keyboard`, `wl_seat`
- [ ] Create `shell/surface.c` — surface creation, buffer attachment
- [ ] Create `shell/tray.c` — `ayatana-indicator` or layer-shell tray
- [ ] Adapt `shell/command_palette.c` — Cairo-drawn overlay
- [ ] Adapt `shell/detached_window.c` — `xdg-toplevel` pop-out
- [ ] Adapt `shell/settings_window.c` — Cairo-rendered settings UI

**Exit criteria:**
- [ ] Notch window appears as layer-shell surface at top of screen
- [ ] Collapsed pill state; hover/click expands to tab bar + content
- [ ] Survives compositor resize and output changes
- [ ] Single-instance enforcement works (Unix socket lock)

**Dependencies:** Phase 1.

---

### Phase 3 — Linux Services Layer

**Objective:** Replace all 22 Windows services with Linux equivalents.

**Tasks:**
- [ ] `MediaService.c` — MPRIS v2 over D-Bus
- [ ] `AudioService.c` — PipeWire / PulseAudio
- [ ] `BrightnessService.c` — `ddcutil` + sysfs backlight
- [ ] `BluetoothService.c` — BlueZ over D-Bus
- [ ] `CalendarService.c` — iCal via libcurl
- [ ] `ClipboardService.c` — Wayland data device + `wl-clipboard` + `tesseract`
- [ ] `DeveloperApiService.c` — local HTTP API + token auth
- [ ] `DocumentService.c` — LibreOffice headless CLI
- [ ] `PdfEditSession.c` — `libpoppler` + `cairo`
- [ ] `InputHookService.c` — `libinput` / `evdev`
- [ ] `LyricsService.c` — LRCLIB via libcurl
- [ ] `ScreenCaptureService.c` — `grim`/`slurp` or `xdg-desktop-portal`
- [ ] `ScreenTimeService.c` — niri IPC + `/proc/stat`
- [ ] `ShelfService.c` — inotify + file operations
- [ ] `ShortcutCatalog.c` — `.desktop` file parsing
- [ ] `SpectrumService.c` — PipeWire monitor + FFT (kissfft)
- [ ] `SystemServices.c` — systemd user service / `.desktop` autostart
- [ ] `TerminalService.c` — spawn terminal via niri IPC
- [ ] `WatcherServices.c` — `udev`, `logind`, `inotify`
- [ ] `WindowListService.c` — niri IPC socket (JSON)
- [ ] New: `services/dbus_helper.c`, `services/niri_ipc.c`, `services/portal.c`

**Exit criteria:**
- [ ] Media service discovers MPRIS player
- [ ] Audio service lists sinks/sources, sets volume/mute
- [ ] Bluetooth service lists paired devices via BlueZ
- [ ] niri IPC lists workspaces and windows
- [ ] Screen capture saves region to clipboard/shelf

**Dependencies:** Phase 2.

---

### Phase 4 — Modules (port logic, replace UI)

**Objective:** Port all 21 modules to C against Linux services.

**Tasks:**
- [ ] `HomeModule.c` — 22 cards, Cairo/Pango, 12-column grid
- [ ] `NowPlayingModule.c`, `ClipboardModule.c`, `NotificationsModule.c`
- [ ] `ShelfModule.c`, `DocumentsModule.c`, `TimerModule.c`
- [ ] `NotesModule.c`, `CalendarModule.c`, `LauncherModule.c`
- [ ] `DesktopsModule.c`, `SearchModule.c`, `SnippetsModule.c`
- [ ] `SoundModule.c`, `DevicesModule.c`, `AiUsageModule.c`
- [ ] `StatsModule.c`, `CuelyModule.c`, `ToolsModule.c`
- [ ] `WindowSnapModule.c`, `BackgroundModules.c`

**Exit criteria:**
- [ ] All modules compile, register, Start/Stop without crashing
- [ ] Tab modules render visible view when opened
- [ ] Background modules produce islands/activities

**Dependencies:** Phases 2 and 3.

---

### Phase 5 — Controls, Views & Polishing

**Objective:** Replace WPF controls/views with Cairo/Pango.

**Tasks:**
- [ ] `Controls/Controls.c` — spectrum, sparkline, ring, bar chart
- [ ] `Controls/TabFlowPanel.c` — tab bar wrap + "More ▾"
- [ ] `Views/HomeView.c`, `Views/NowPlayingView.c`, `Views/ClipboardView.c`, `Views/ShelfView.c`
- [ ] `Views/FitBox.c`, `Views/HomeCards.c`, `Views/ShortcutPicker.c`, `Views/TimerView.c`, `Views/ViewKit.c`

**Exit criteria:**
- [ ] Controls render at multiple DPIs
- [ ] Tab flow wraps and shows "More ▾"
- [ ] Home card add/move/resize/remove works

**Dependencies:** Phase 4.

---

### Phase 6 — Packaging, CI & Distribution

**Objective:** Installable Arch packages and CI.

**Tasks:**
- [ ] Create `PKGBUILD` (AUR)
- [ ] Create `notchx.desktop` (autostart + menu entry)
- [ ] Create systemd user service unit file
- [ ] Add Arch Linux job to `.github/workflows/build.yml`
- [ ] Finalize `build.sh` packaging flags

**Exit criteria:**
- [ ] `makepkg -si` builds and installs on Arch Linux
- [ ] Binary runs from installed location with correct XDG paths
- [ ] CI builds on push to `main`

**Dependencies:** All previous phases.

---

## Cross-Phase Dependencies

```
Phase 0 → Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6
```

Phase 3 depends on Phase 2 (Wayland display/event loop). Phase 4 depends on Phase 2 (tab views) and Phase 3 (service calls). Phase 5 depends on Phase 4.

---

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Memory > 80 MB RSS | Raw C + Cairo/Pango only; avoid GTK/Qt/Avalonia; measure RSS early |
| Wayland compositor differences | Target `zwlr_layer_shell_v1` + `xdg_toplevel`; test on niri |
| niri IPC changes | Pin niri version in CI; abstract behind `niri_ipc.c` |
| No native tray in niri | `ayatana-indicator` or layer-shell tray window |
| Global hotkeys without Win32 | niri keybinds + `libinput`/`ydotool` fallback |
| PDF without PDFsharp/Word COM | `libpoppler` + `cairo`; LibreOffice headless only |
| OCR without Windows OCR | `tesseract` C API (`libtesseract`) |
| Single-instance without mutex | Unix domain socket lock file in XDG runtime dir |

---

## Open Questions

1. Build system: `meson` vs `CMake` vs `make`? (Recommendation: `meson`)
2. UI toolkit: raw Cairo/Pango vs lightweight immediate-mode (e.g., `nuklear`)?
3. Tray: `ayatana-indicator` vs custom layer-shell tray window?
4. Distribution: AUR `PKGBUILD` only vs flatpak/AppImage?
5. FFT library: `kissfft` vs `FFTW`?
6. Developer API HTTP: `libmicrohttpd` vs raw BSD sockets?

---

## Remote Repo Connection (Implementation Agent Only)

The target remote is `https://github.com/femnixx/notchx-linux-port.git`. The current local remote is `origin → https://github.com/Navneet035/NotchX.git`. Connecting to the new remote requires git mutating commands (`git remote set-url`, `git push`, etc.) which this plan agent cannot execute. An implementation-capable agent must:

1. Update the git remote to `https://github.com/femnixx/notchx-linux-port.git`
2. Push the plan files (and subsequent implementation) to that remote

---

## Success Criteria

- NotchX builds on Arch Linux with the chosen C build system
- Installed binary runs on niri and shows the pill at top of screen
- Hover/click expands the notch; tabs switch; modules load
- Memory footprint ≤ 80 MB RSS at idle with default modules
- Settings persist to `~/.config/notchx/settings.json`
- Uninstall leaves no residue outside XDG dirs
