# Go & Desktop UI Frameworks — Reusable Antigravity Skills

A curated, source-inspected collection of **8 reusable Antigravity agent skills** distilled from eight popular open-source Go desktop GUI, GUI automation, and terminal UI (TUI) repositories, plus framework selection guidance, implementation references, and licensing attributions.

> **Important:** This repository contains **original instructional skill guides and documentation only**—it does **not** redistribute or mirror the source trees of the reference frameworks. Each skill documents verified APIs, architectural patterns, common pitfalls, and proper upstream attribution.

---

## Included Skills

| Skill | Folder | Focus | Primary Reference Repos |
| --- | --- | --- | --- |
| **Desktop GUI Development** | [`skills/desktop-gui-development`](skills/desktop-gui-development/SKILL.md) | Framework selection, Fyne `fyne.Do`, Wails v3 services, WebView2 STA & dispatch | Fyne, Wails, WebView |
| **Desktop & Terminal UI Components** | [`skills/desktop-ui-components`](skills/desktop-ui-components/SKILL.md) | Data-bound widgets, tables, trees, gauges, view-model separation | Fyne, Wails, Lipgloss v2, Termui v3, Lazygit |
| **Window Management & System Tray** | [`skills/window-management-tray`](skills/window-management-tray/SKILL.md) | Tray icon ownership, close-to-tray, `PerMonitorV2` DPI, single-instance, autostart | Wails v3, Fyne, WebView, RobotGo |
| **Keyboard & Mouse Interaction** | [`skills/keyboard-mouse-interaction`](skills/keyboard-mouse-interaction/SKILL.md) | Thread-affine `RegisterHotKey`, `MOD_NOREPEAT`, context-scoped keybindings + guards | Wails v3, Lazygit, Bubble Tea v2, RobotGo |
| **GUI Automation & Desktop OS** | [`skills/gui-automation-desktop`](skills/gui-automation-desktop/SKILL.md) | `purego` vs Cgo, `LockOSThread()` Windows clipboard retries, GDI handle cleanup | RobotGo |
| **Desktop Animation & Motion** | [`skills/desktop-animation-motion`](skills/desktop-animation-motion/SKILL.md) | Easing curves, `Start()`/`Stop()` lifecycle, `tea.Tick` without idle CPU burn | Fyne, Bubble Tea v2 |
| **UI Layout & Styling** | [`skills/ui-layout-and-styling`](skills/ui-layout-and-styling/SKILL.md) | Fyne `BorderLayout`, Lipgloss CSS-style tokens, Termui `Grid`, Lazygit `boxlayout` | Fyne, Lipgloss v2, Termui v3, Lazygit |
| **Cross-Platform Desktop Architecture** | [`skills/cross-platform-desktop-architecture`](skills/cross-platform-desktop-architecture/SKILL.md) | Core/UI separation, Elm Architecture (`Init`/`Update`/`View`), native vs cross-platform | Lazygit, Wails v3, Bubble Tea v2, Fyne, WebView |

---

## Framework Comparison & Selection Matrix

| Framework | Category | License | Module / Core | When to Use | When to Avoid |
| --- | --- | --- | --- | --- | --- |
| **[Fyne](https://github.com/fyne-io/fyne)** | Desktop/Mobile GUI | BSD 3-Clause | `fyne.io/fyne/v2` | Cross-platform native Go apps without JS/HTML | Pixel-custom CSS designs or zero-Cgo Windows builds |
| **[Wails](https://github.com/wailsapp/wails)** | Go + Web Frontend | MIT | `github.com/wailsapp/wails/v3` | Rich HTML/TS/React desktop apps with Go backends & systray | Ultra-low-RAM background tray utilities where WebView2 adds memory |
| **[WebView](https://github.com/webview/webview)** | Minimal Embedded WebView | MIT | `webview/webview.h` | Tiny C/C++/FFI hosts needing one HTML5 view + JS bindings | Full multi-window + tray apps (use Wails v3 instead) |
| **[RobotGo](https://github.com/go-vgo/robotgo)** | GUI Automation | Apache 2.0 *(clipboard: BSD-3)* | `github.com/go-vgo/robotgo` | Programmatic mouse/keyboard input, window handles, screen reads | Simple hotkey apps (use `RegisterHotKey` rather than full automation hooks) |
| **[Bubble Tea](https://github.com/charmbracelet/bubbletea)** | TUI Framework | MIT | `charm.land/bubbletea/v2` | Interactive terminal apps using The Elm Architecture | Native desktop GUI windows |
| **[Lipgloss](https://github.com/charmbracelet/lipgloss)** | TUI Styling & Layout | MIT | `charm.land/lipgloss/v2` | Declarative terminal styling, borders, tables, lists, trees | GUI canvas rendering |
| **[Termui](https://github.com/gizak/termui)** | TUI Dashboards | MIT | `github.com/gizak/termui/v3` | Proportional terminal monitoring dashboards & charts | Complex interactive text-input workflows |
| **[Lazygit](https://github.com/jesseduffield/lazygit)** | Reference TUI App | MIT | `github.com/jesseduffield/lazygit` | Reference architecture for context stacks, keybinding guards, and presentation separation | Direct library import (study as an architectural reference) |

---

## Installation for Antigravity

Copy any or all folders from [`skills/`](skills) into your global Antigravity skills directory (or a project's `.agents/skills/` directory):

### Windows (PowerShell)

```powershell
# Install globally for all projects on your machine:
$dest = "$env:USERPROFILE\.agents\skills"
New-Item -ItemType Directory -Path $dest -Force | Out-Null
Copy-Item -Path ".\skills\*" -Destination $dest -Recurse -Force
```

### macOS / Linux

```bash
mkdir -p ~/.agents/skills
cp -R ./skills/* ~/.agents/skills/
```

Antigravity automatically discovers each `<skill-name>/SKILL.md` via progressive disclosure (injecting its `name` and `description` and loading the full guide on demand when relevant).

---

## Recommended Architecture for Lightweight Windows Utilities (e.g., SnapText)

For a Windows background screenshot + instant OCR utility where **minimum idle RAM/CPU** and **native Windows APIs** (`RegisterHotKey`, `BitBlt`, `PerMonitorV2`, `Windows.Media.Ocr`, `NotifyIcon`, multi-format `IDataObject` clipboard) are top priorities:
- **Recommended Production Stack:** Native **C# / .NET 8 WPF** (used in [ScreenText-OCR](https://github.com/gameszoom325-cell/ScreenText-OCR)), applying the architectural, hotkey, tray, DPI, and clipboard reliability patterns distilled from **Wails v3**, **Fyne**, **RobotGo**, and **Lazygit**—without bundling Chromium/WebView2 or Cgo dependencies.
- **Alternative if Cross-Platform Go is Required:** **Fyne v2** (with `fyne.io/systray`) for pure-Go UI, or **Wails v3** if a web frontend is strictly required and WebView2 idle memory is acceptable (closing/destroying the WebView window when minimized to tray).

---

## Attribution & Licensing

All eight reference projects retain their original copyrights and licenses:
- **Fyne** — Copyright (C) 2018 Fyne.io developers — [BSD 3-Clause License](https://github.com/fyne-io/fyne/blob/master/LICENSE)
- **Wails** — Copyright (c) 2018-Present Lea Anthony — [MIT License](https://github.com/wailsapp/wails/blob/master/LICENSE)
- **WebView** — Copyright (c) 2017 Serge Zaitsev, Copyright (c) 2022 Steffen André Langnes — [MIT License](https://github.com/webview/webview/blob/master/LICENSE)
- **RobotGo** — Copyright (c) 2016-2026 AtomAI — [Apache License 2.0](https://github.com/go-vgo/robotgo/blob/master/LICENSE) (`clipboard_windows.go`: Copyright 2013 `@atotto`, BSD 3-Clause)
- **Bubble Tea** — Copyright (c) 2020-2026 Charmbracelet, Inc. — [MIT License](https://github.com/charmbracelet/bubbletea/blob/master/LICENSE)
- **Lipgloss** — Copyright (c) 2021-2026 Charmbracelet, Inc. — [MIT License](https://github.com/charmbracelet/lipgloss/blob/master/LICENSE)
- **Termui** — Copyright (c) 2015 Zack Guo — [MIT License](https://github.com/gizak/termui/blob/master/LICENSE)
- **Lazygit** — Copyright (c) 2018 Jesse Duffield — [MIT License](https://github.com/jesseduffield/lazygit/blob/master/LICENSE)
