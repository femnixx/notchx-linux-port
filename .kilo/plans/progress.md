# NotchX Port to Arch Linux + niri — Progress Tracking

## Project Context
- **Source:** NotchX (Windows, .NET 8, WPF) at `C:\Users\femni\projects\NotchX`
- **Target:** Arch Linux + niri (Wayland), language C, memory footprint 40–80 MB RSS
- **Plan file:** `.kilo/plans/1796165066220-notchx-linux-port-phases.md`
- **Remote repo (implementation agent only):** `https://github.com/femnixx/notchx-linux-port.git`
  - Current local remote: `origin → https://github.com/Navneet035/NotchX.git`
  - Connecting to the new remote requires git mutating commands — must be done by an implementation-capable agent.

## Overall Status
- [ ] Phase 0 — Foundation & Build System
- [ ] Phase 1 — Core Service Locator & Module System (C)
- [ ] Phase 2 — Wayland Shell & Notch Window
- [ ] Phase 3 — Linux Services Layer
- [ ] Phase 4 — Modules (port logic, replace UI)
- [ ] Phase 5 — Controls, Views & Polishing
- [ ] Phase 6 — Packaging, CI & Distribution

---

## Phase 0 — Foundation & Build System
**Objective:** C project skeleton, build system, XDG directory layout.

### Tasks
- [ ] Replace `Notchify.csproj` with `meson.build`
- [ ] Replace `build.ps1` with `build.sh`
- [ ] Remove `app.manifest`
- [ ] Create `main.c` — Wayland display connection, event loop
- [ ] Create `config_paths.c` — XDG base directory resolution
- [ ] Create `log.c` — logging to XDG cache dir
- [ ] Adapt `Core/AppInfo.cs` → `app_info.h/.c`

### Exit Criteria
- [ ] Project builds on Arch Linux, produces a binary
- [ ] Binary starts, connects to Wayland compositor, logs to XDG cache
- [ ] Binary exits cleanly on `SIGTERM` / `Ctrl+C`

### Dependencies
- None

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 1 — Core Service Locator & Module System (C)
**Objective:** Reimplement core module infrastructure in C.

### Tasks
- [ ] Remove `Core/Native.cs` (Win32 P/Invoke gone)
- [ ] Create `notch.h/.c` — service locator struct
- [ ] Create `module.h/.c` — `NotchModule` struct with function pointers
- [ ] Create `module_registry.h/.c` — module array, enable/disable, ordering
- [ ] Create `activity_hub.h/.c` — live activities + islands queue
- [ ] Create `settings.h/.c` — JSON parse/write to XDG config
- [ ] Create `json_store.c` — per-feature JSON in XDG data dir
- [ ] Create `observable.c` — observer/dirty-flag mechanism
- [ ] Keep: `Ui.c`, `ThemePresets.c`, `ClockFormat.c`, `LayoutEditor.c`

### Exit Criteria
- [ ] Dummy module registers, enables/disables, lists commands
- [ ] ActivityHub upserts live activity, shows island, dismisses it
- [ ] Settings load/save round-trip to JSON

### Dependencies
- Phase 0 complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 2 — Wayland Shell & Notch Window
**Objective:** Wayland-native notch window using `zwlr_layer_shell_v1`.

### Tasks
- [ ] Create `shell/app.c` + `shell/notch_window.c` — layer-shell surface, 3 states
- [ ] Create `shell/theme.c` — C color/style structs from settings JSON
- [ ] Create `shell/glass_backdrop.c` — region blur or opaque fallback
- [ ] Create `shell/wayland_display.c` — Wayland display + layer-shell globals
- [ ] Create `shell/input.c` — pointer/keyboard via Wayland input interfaces
- [ ] Create `shell/surface.c` — surface creation, buffer attachment
- [ ] Create `shell/tray.c` — `ayatana-indicator` or layer-shell tray
- [ ] Adapt `shell/command_palette.c` — Cairo-drawn overlay
- [ ] Adapt `shell/detached_window.c` — `xdg-toplevel` pop-out
- [ ] Adapt `shell/settings_window.c` — Cairo-rendered settings UI

### Exit Criteria
- [ ] Notch window appears as layer-shell surface at top of screen
- [ ] Collapsed pill state; hover/click expands to tab bar + content
- [ ] Survives compositor resize and output changes
- [ ] Single-instance enforcement works (Unix socket lock)

### Dependencies
- Phase 1 complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 3 — Linux Services Layer
**Objective:** Replace all 22 Windows services with Linux/niri equivalents.

### Tasks (all 22 services)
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

### New files
- [ ] `services/dbus_helper.c` — D-Bus connection wrapper
- [ ] `services/niri_ipc.c` — Unix domain socket client to niri IPC
- [ ] `services/portal.c` — `xdg-desktop-portal` wrapper

### Exit Criteria
- [ ] Media service discovers MPRIS player
- [ ] Audio service lists sinks/sources, sets volume/mute
- [ ] Bluetooth service lists paired devices via BlueZ
- [ ] niri IPC lists workspaces and windows
- [ ] Screen capture saves region to clipboard/shelf

### Dependencies
- Phase 2 complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 4 — Modules (port logic, replace UI)
**Objective:** Port all 21 modules to C against Linux services.

### Tasks (all 21 modules)
- [ ] `HomeModule.c` — 22 cards, Cairo/Pango, 12-column grid
- [ ] `NowPlayingModule.c`, `ClipboardModule.c`, `NotificationsModule.c`
- [ ] `ShelfModule.c`, `DocumentsModule.c`, `TimerModule.c`
- [ ] `NotesModule.c`, `CalendarModule.c`, `LauncherModule.c`
- [ ] `DesktopsModule.c`, `SearchModule.c`, `SnippetsModule.c`
- [ ] `SoundModule.c`, `DevicesModule.c`, `AiUsageModule.c`
- [ ] `StatsModule.c`, `CuelyModule.c`, `ToolsModule.c`
- [ ] `WindowSnapModule.c`, `BackgroundModules.c`

### Exit Criteria
- [ ] All modules compile, register, Start/Stop without crashing
- [ ] Tab modules render visible view when opened
- [ ] Background modules produce islands/activities

### Dependencies
- Phases 2 and 3 complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 5 — Controls, Views & Polishing
**Objective:** Replace WPF controls/views with Cairo/Pango.

### Tasks
- [ ] `Controls/Controls.c` — spectrum, sparkline, ring, bar chart
- [ ] `Controls/TabFlowPanel.c` — tab bar wrap + "More ▾"
- [ ] `Views/HomeView.c`, `Views/NowPlayingView.c`, `Views/ClipboardView.c`, `Views/ShelfView.c`
- [ ] `Views/FitBox.c`, `Views/HomeCards.c`, `Views/ShortcutPicker.c`, `Views/TimerView.c`, `Views/ViewKit.c`

### Exit Criteria
- [ ] Controls render at multiple DPIs
- [ ] Tab flow wraps and shows "More ▾"
- [ ] Home card add/move/resize/remove works

### Dependencies
- Phase 4 complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Phase 6 — Packaging, CI & Distribution
**Objective:** Installable Arch packages and CI.

### Tasks
- [ ] Create `PKGBUILD` (AUR)
- [ ] Create `notchx.desktop` (autostart + menu entry)
- [ ] Create systemd user service unit file
- [ ] Add Arch Linux job to `.github/workflows/build.yml`
- [ ] Finalize `build.sh` packaging flags

### Exit Criteria
- [ ] `makepkg -si` builds and installs on Arch Linux
- [ ] Binary runs from installed location with correct XDG paths
- [ ] CI builds on push to `main`

### Dependencies
- All previous phases complete

### Status
- [ ] Not started
- [ ] In progress
- [ ] Blocked
- [ ] Complete

**Notes:**

---

## Open Decisions
- [ ] Build system: meson / CMake / make
- [ ] UI toolkit: raw Cairo/Pango vs lightweight immediate-mode (e.g., nuklear)
- [ ] Tray: ayatana-indicator vs custom layer-shell tray window
- [ ] Distribution: AUR only vs flatpak / AppImage
- [ ] FFT library: kissfft vs FFTW
- [ ] Developer API HTTP: libmicrohttpd vs raw BSD sockets

## Blockers
(None recorded yet)
