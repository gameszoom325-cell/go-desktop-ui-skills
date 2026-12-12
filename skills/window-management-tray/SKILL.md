---
name: window-management-tray
description: >-
  Guides native desktop window management, multi-monitor DPI scaling, frameless overlays,
  system tray integration, single-instance enforcement, and OS startup registration based on
  Wails v3, Fyne, WebView, and RobotGo. Use when building background tray utilities or multi-window apps.
---

# Window Management & System Tray Skill

Use this skill when implementing background desktop utilities, system tray icons, multi-monitor DPI-aware overlays, non-focus-stealing floating panels, single-instance locking, or launch-on-startup behavior.

---

## 1. Core Architectural Patterns (Distilled from Inspected Repos)

### A. System Tray Ownership & Dark/Light Icon Handling (`wails/v3/pkg/application/systemtray_windows.go`)
- Track icon handle ownership explicitly (`currentIconOwned bool`) and call `DestroyIcon` only on owned handles that are no longer active—never destroy shared system icon handles.
- Support theme-aware tray icons (`lightModeIcon` / `darkModeIcon`) and update tooltip/menu labels whenever background state or shortcuts change.
- For Go-only tray apps without a heavy webview, Fyne uses `fyne.io/systray` (`fyne/go.mod`) via `desktop.App.SetSystemTrayMenu(...)` and `SetSystemTrayIcon(...)`.

### B. Hide-to-Tray Without Destroying Background State
- Intercept window close events (`Window.SetCloseIntercept` in Fyne, `Closing` / `ShouldClose` in Wails/WPF) when "Run in Background" is enabled: hide the main window instead of terminating the message loop, and trim working-set memory while idle.
- Keep global hotkey sinks and tray message loops alive independently of the main dashboard window.

### C. Multi-Monitor & Per-Monitor DPI Scaling (`robotgo_win.go`, `webview_window_windows.go`)
- Always enable **`PerMonitorV2`** DPI awareness in the application manifest or `SetProcessDpiAwarenessContext`.
- On mixed-DPI multi-monitor setups (e.g., 100% + 150%), read per-window/per-monitor DPI via `GetDpiForWindow` or `GetDpiForMonitor` (`robotgo_win.go:ScaleF`, `wails:lastKnownDPI`).
- **Critical insight from Wails (`webview_window_windows.go`):** Never capture DPI while a window is minimized (Windows parks minimized windows offscreen at a different coordinate/DPI). Cache `lastKnownDPI` only while non-minimized, and for fullscreen capture overlays, spawn one borderless `Topmost` overlay per physical monitor positioned at exact physical `rcMonitor` coordinates.

### D. Single-Instance Enforcement & Autostart (`wails/v3/pkg/application/single_instance_windows.go`, `autostart_windows.go`)
- Prevent duplicate background processes using a named Win32 `Mutex` + named event/IPC pipe so a second launch activates the existing window instead of spawning a duplicate tray instance.
- Implement Windows startup cleanly via `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` passing a `--minimized` flag so startup launches directly into the tray without flashing a window.

---

## 2. Implementation Patterns

### Fyne System Tray + Close-to-Tray (`fyne/driver/desktop`)
```go
if desk, ok := a.(desktop.App); ok {
	menu := fyne.NewMenu("SnapText",
		fyne.NewMenuItem("Open Dashboard", func() { w.Show() }),
		fyne.NewMenuItem("Quick Capture", func() { triggerCapture() }),
	)
	desk.SetSystemTrayMenu(menu)
}
w.SetCloseIntercept(func() {
	w.Hide() // Keep running in tray
})
```

### Non-Focus-Stealing Floating Results Panel
When displaying a floating panel after a global hotkey capture, never steal keyboard focus from the user's active app (so `Ctrl+V` works immediately in Notepad/Word/browsers):
- In WPF: set `ShowActivated="False"` and `Topmost="True"`.
- In Win32: use `SWP_NOACTIVATE` (`0x0010`) with `SetWindowPos` / `WS_EX_NOACTIVATE` until the user explicitly clicks the panel.

---

## 3. Common Mistakes to Avoid

1. **Spanning a single WPF/Win32 overlay across mixed-DPI monitors:** Causes blurry scaling and offset mouse selection coordinates. Use one overlay per physical monitor or convert via `GetDpiForMonitor`.
2. **Leaking Win32 `HICON` / `HBITMAP` / `HDC` handles:** Always pair `CreateCompatibleDC` with `DeleteDC`, `GetDC` with `ReleaseDC`, and `CreateCompatibleBitmap` with `DeleteObject`.
3. **Destroying shared icon handles in tray updates:** Follow Wails v3's `releaseIcon` ownership check before calling `DestroyIcon`.
4. **Spawning duplicate background tray processes:** Always guard startup with a named OS mutex + activation handoff.

---

## 4. Reference Repositories & Licensing

- **Wails v3** (`v3/pkg/application/systemtray_windows.go`, `webview_window_windows.go`, `single_instance_windows.go`, `autostart_windows.go`) — https://github.com/wailsapp/wails — **MIT License**
- **Fyne** (`driver/desktop`) — https://github.com/fyne-io/fyne — **BSD 3-Clause License**
- **WebView** (`core/include/webview/detail/platform/windows/dpi.hh`) — https://github.com/webview/webview — **MIT License**
- **RobotGo** (`robotgo_win.go`) — https://github.com/go-vgo/robotgo — **Apache 2.0 License**
