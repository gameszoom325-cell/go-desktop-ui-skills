---
name: cross-platform-desktop-architecture
description: >-
  Guides production desktop and TUI software architecture, cleanly separating core domain
  services from UI shells using patterns from Lazygit, Wails v3, Bubble Tea v2, Fyne,
  and WebView. Use when architecting multi-screen applications or choosing platform stacks.
---

# Cross-Platform Desktop Architecture Skill

Use this skill when architecting a non-trivial desktop or terminal application—deciding how to structure domain services, UI layers, concurrency, IPC, testing, and packaging.

---

## 1. Proven Architectural Blueprints from Inspected Codebases

### A. Domain / UI Separation (from Lazygit `pkg/commands` vs `pkg/gui`)
- Keep OS/domain logic (process execution, OCR, filesystem history, settings persistence, clipboard) in an independent core package with **zero dependency on UI widgets**.
- Keep UI controllers, presentation formatters (`pkg/gui/presentation`), and context/state trees (`pkg/gui/context`) in the UI layer.
- Benefits: Core pipelines (such as OCR layout reconstruction, settings serialization, and clipboard writers) can be unit-tested in < 2 seconds without launching GUI windows.

### B. The Elm Architecture for Predictable State (from Bubble Tea v2 `tea.go`)
- Model state as an immutable or centralized struct (`Model`).
- Route all events (`KeyPressMsg`, `MouseMsg`, `WindowSizeMsg`, async OCR results) through `Update(msg) -> (Model, Cmd)`.
- Perform side effects (OCR, file I/O, network) asynchronously in `Cmd` functions, returning result messages back to `Update`—never mutate UI state from ad-hoc background goroutines.

### C. Host-Frontend Bridge & Service Transport (from Wails v3 & WebView)
- When embedding a web UI (HTML/CSS/TS), bundle static assets with `embed.FS` (no external web server required), expose Go methods cleanly through typed bindings/IPC, and enforce single-thread UI marshaling (`webview_dispatch` / `InvokeSync`).
- Keep **heavy** tasks (image decoding, OCR, file indexing) in native backend workers, not in WebView JavaScript.

### D. Native OS Utility Architecture (Applied to Windows Screenshot + OCR)
Do **not** force cross-platform abstractions when a single OS delivers massive RAM/CPU and native API advantages:
- For a Windows-only lightweight tray utility, native **.NET 8 WPF + Win32 (`RegisterHotKey`, `BitBlt`, `NotifyIcon`) + WinRT (`Windows.Media.Ocr`)** avoids bundling Chromium, Cgo, or external OCR engines, achieving ~0% idle CPU and ~31–75 MB idle RAM.
- For **cross-platform Go** desktop apps:
  - Choose **Fyne** for pure-Go native widgets without HTML/JS.
  - Choose **Wails v3** for rich HTML/TS/React UIs backed by Go.
  - Choose **Bubble Tea v2 + Lipgloss v2** for interactive CLI/TUI tools (and **Termui v3** for read-only terminal dashboards).
  - Use **RobotGo** (`purego` mode preferred) strictly when cross-platform GUI automation is required.

---

## 2. Production Checklist

1. **Core Library Isolation:** Put business logic in `<App>.Core` / `pkg/commands` with automated unit & integration tests.
2. **Thread-Safe UI Boundary:** Marshal every background callback onto the UI thread (`fyne.Do`, `webview_dispatch`, `Dispatcher.BeginInvoke`, or Elm `Cmd`).
3. **Graceful Resource Lifecycle:** Dispose image/GDI/COM handles immediately in `defer` / `using` blocks; trim working set when hidden to tray; guard single-instance startup.
4. **Keep Reference Repos Separate:** Store third-party reference code outside your production repo, honor BSD-3-Clause / MIT / Apache-2.0 notices, and never vendor unnecessary frameworks.

---

## 3. Reference Repositories & Licensing

- **Lazygit** — https://github.com/jesseduffield/lazygit — **MIT License**
- **Wails** — https://github.com/wailsapp/wails — **MIT License**
- **Bubble Tea** — https://github.com/charmbracelet/bubbletea — **MIT License**
- **Fyne** — https://github.com/fyne-io/fyne — **BSD 3-Clause License**
- **WebView** — https://github.com/webview/webview — **MIT License**
- **RobotGo** — https://github.com/go-vgo/robotgo — **Apache 2.0 License**
- **Lipgloss** — https://github.com/charmbracelet/lipgloss — **MIT License**
- **Termui** — https://github.com/gizak/termui — **MIT License**
