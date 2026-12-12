---
name: keyboard-mouse-interaction
description: >-
  Guides global OS hotkey registration, thread-affine Win32 hotkey loops, context-scoped
  keybinding dispatch with guards, and mouse hit-testing using patterns from Wails v3,
  Lazygit, Bubble Tea v2, and RobotGo. Use when implementing shortcuts, overlays, or input routing.
---

# Keyboard & Mouse Interaction Skill

Use this skill when implementing global desktop shortcuts (`Alt+S`), interactive hotkey recorders, context-aware keyboard bindings, or precision mouse drag/hit-testing in desktop or terminal apps.

---

## 1. Global Shortcuts Pattern (from Wails v3 `global_shortcut_windows.go`)

Win32 `RegisterHotKey` is **thread-affine**: `WM_HOTKEY` messages are posted strictly to the thread that owns the target `HWND`.
1. Always register and unregister hotkeys on the main UI/message-loop thread (Wails v3 wraps calls in `InvokeSync` targeting `mainThreadWindowHWND`).
2. Always include `MOD_NOREPEAT` (`0x4000`) so holding down `Alt + S` does not spam repeated capture events.
3. Explicitly handle `ERROR_HOTKEY_ALREADY_REGISTERED` (when another application owns the shortcut) and surface a clear, non-fatal conflict message in Settings.
4. Provide a single toggle to unregister/pause all global shortcuts without exiting the app.

---

## 2. Context-Scoped Keybindings & Guards (from Lazygit `pkg/gui/types/keybindings.go`)

Lazygit scales dozens of panels cleanly without key conflicts by binding keys to explicit **contexts** plus **Guard decorators**:
- Every binding specifies `ViewName` (empty `""` for global, or a specific panel context key), `Keys`, `Handler`, `Description`, and optional `GetDisabledReason() *DisabledReason`.
- **Guards** (`type Guard func(func() error) func() error`, e.g., `OutsideFilterMode`, `NoPopupPanel`) wrap handlers so modal overlays or search inputs cleanly intercept keys without leaking to underlying views.
- Keep `DescriptionFunc` and `GetDisabledReason` fast (never run I/O inside keybinding status queries).

---

## 3. Declarative Mouse & Key Events (from Bubble Tea v2 & Fyne)

- **Bubble Tea v2 (`bubbletea/tea.go`):** `View.OnMouse` lets rendered views compute hit-test regions from the latest layout without breaking unidirectional data flow (`Model.Update(msg)`).
- **Fyne (`driver/desktop`):** Implement `desktop.Hoverable`, `desktop.Mouseable`, and `desktop.Keyable` on custom canvas objects (e.g., crosshair selection overlays or zoomable image canvases) for smooth cursor feedback and drag gestures.
- **Drag-Selection UX Pattern:** On mouse down, capture the mouse (`CaptureMouse`), record anchor point, draw live selection bounds + dimension pill, and on `Escape` or right-click cancel cleanly while releasing mouse capture.

---

## 4. Common Mistakes to Avoid

1. **Calling `RegisterHotKey` from a worker goroutine without a message loop:** `WM_HOTKEY` will never fire because worker threads have no pumped `HWND` message queue.
2. **Omitting `MOD_NOREPEAT`:** Causes rapid double-captures if the user holds the shortcut slightly too long.
3. **Using a low-level global keyboard hook (`WH_KEYBOARD_LL`) for simple shortcuts:** Avoid `WH_KEYBOARD_LL` unless strictly necessary—it inspects every keystroke system-wide, increases privacy risk, and can trigger antivirus heuristics. Prefer `RegisterHotKey`.
4. **Stealing `Escape` / `Ctrl+C` while an editable `TextBox` is focused:** Guard global/window-level shortcuts so text editors receive standard editing keys normally.

---

## 5. Reference Repositories & Licensing

- **Wails v3** (`v3/pkg/application/global_shortcut_windows.go`) — https://github.com/wailsapp/wails — **MIT License**
- **Lazygit** (`pkg/gui/types/keybindings.go`, `pkg/gui/context/`) — https://github.com/jesseduffield/lazygit — **MIT License**
- **Bubble Tea v2** (`tea.go`, `key.go`, `mouse.go`) — https://github.com/charmbracelet/bubbletea — **MIT License**
- **RobotGo** (`key/`, `mouse/`) — https://github.com/go-vgo/robotgo — **Apache 2.0 License**
