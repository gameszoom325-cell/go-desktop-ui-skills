---
name: gui-automation-desktop
description: >-
  Guides desktop GUI automation, programmatic screen capture, window handle targeting,
  pure-Go vs Cgo system calls, and thread-safe Windows clipboard handling based on RobotGo.
  Use when automating mouse/keyboard, capturing screens, or manipulating the OS clipboard.
---

# GUI Automation & Desktop OS Integration Skill

Use this skill when automating desktop workflows, capturing display regions, locating/focusing native windows, or reading/writing the Windows clipboard reliably.

---

## 1. Pure-Go (`purego`) vs Cgo Architecture (`robotgo`)

Inspecting `github.com/go-vgo/robotgo` reveals two distinct build strategies:
- **Cgo backend (`robotgo.go`):** Links `-lgdi32 -luser32` on Windows, Cocoa/ScreenCaptureKit on macOS, and `-lX11 -lXtst` on Linux. Requires GCC/MinGW-w64 or LLVM-MinGW on Windows.
- **Pure-Go backend (`robotgo_purego.go`, `windows_n.go`, `ebitengine/purego`):** Calls OS shared libraries (`user32.dll`, `gdi32.dll`, Wayland/libei) directly without a C compiler (`CGO_ENABLED=0` / purego). Prefer pure-Go / `golang.org/x/sys/windows` syscalls whenever possible to eliminate C toolchain dependencies.

---

## 2. Rock-Solid Windows Clipboard Pattern (`robotgo/clipboard/clipboard_windows.go`)

Windows clipboard operations fail intermittently in production if two critical Win32 rules are violated:

1. **OS-Thread Affinity (`runtime.LockOSThread()`):**
   `OpenClipboard` and `CloseClipboard` **must** execute on the exact same OS thread. In Go, a goroutine can migrate OS threads between calls unless locked with `runtime.LockOSThread()` + `defer runtime.UnlockOSThread()`.
2. **Retry Loop (`waitOpenClipboard` / `retryRead`):**
   Clipboard managers (Windows Clipboard History, RDP, Slack, etc.) briefly hold `OpenClipboard` immediately after another process writes. Retry `OpenClipboard` and `GetClipboardData` with a short backoff (e.g., 1–25 ms retries up to ~150–1000 ms) instead of failing on the first `CLIPBRD_E_CANT_OPEN`.
3. **Clear `SetLastError(0)` before `GlobalUnlock`:**
   `GlobalUnlock` returns `0` both when lock count reaches zero (success) and on error; always clear last error first before checking `GetLastError`.
4. **Dual-Format Clipboard (`Text` + `Bitmap`):**
   When placing both `CF_UNICODETEXT` and `CF_DIB`/`Bitmap` into one clipboard data object, provide a toggle for **Text-Only Mode** because some web/chat apps prioritize image attachments over text on `Ctrl + V`.

---

## 3. Window & Display Scaling Helpers (`robotgo_win.go`)

- Locate windows via `FindWindow` / `GetForegroundWindow` **before** activating an overlay window so you record the true target window context.
- Read per-window DPI with `GetDpiForWindow(hwnd)` (`Scale = float64(dpi) / 96.0`) and use `GetSystemMetricsForDpi` rather than assuming `96 DPI` (100% scaling).
- Dispose GDI bitmaps (`FreeBitmap` in RobotGo Cgo / `DeleteObject` in Win32) immediately after encoding or OCR to prevent GDI handle exhaustion.

---

## 4. Common Mistakes to Avoid

1. **Continuous polling / background screen grabbing:** Never run a capture loop in the background; capture only on explicit hotkey or user trigger.
2. **Capturing without locking OS thread for Win32 clipboard:** Causes random `ERROR_CLIPBOARD_NOT_OPEN` failures under Go's M:N scheduler.
3. **Forgetting macOS Screen Recording / Accessibility permissions** or **Wayland vs X11 differences** (`libei`/Wayland portal vs `XTest`) when targeting cross-platform automation.
4. **Never bypassing security boundaries:** Do not attempt to capture Windows Secure Desktop (UAC/lock screen) or automate anti-bot checks.

---

## 5. Reference Repository & Licensing

- **RobotGo** — https://github.com/go-vgo/robotgo — **Apache License 2.0** (Note: `clipboard/clipboard_windows.go` incorporates `@atotto/clipboard` code under a **BSD 3-Clause** notice—preserve both notices when reusing).
