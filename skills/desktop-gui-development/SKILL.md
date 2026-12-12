---
name: desktop-gui-development
description: >-
  Guides Go and lightweight Windows desktop GUI development using Fyne v2, Wails v2/v3,
  and WebView. Use when choosing a desktop GUI framework, structuring an application entry
  point, embedding web frontends, or avoiding thread-affinity and memory pitfalls.
---

# Desktop GUI Development Skill

Use this skill when designing or building a desktop GUI application and deciding between native Go GUI (**Fyne**), Go + web frontend (**Wails**), minimal embedded webview (**WebView**), or OS-native toolkits (such as .NET WPF/WinRT on Windows when ultra-low idle RAM and native OS OCR/capture APIs are the primary requirement).

---

## 1. Framework Selection Guidance

| Framework | Architecture | Best For | Avoid When | Idle Footprint |
| --- | --- | --- | --- | --- |
| **Fyne** (`fyne.io/fyne/v2`) | Pure Go API over OpenGL/GLFW + software/GLES driver | Cross-platform desktop/mobile apps written 100% in Go without JS/CSS | You need pixel-exact custom HTML/CSS designs or zero-Cgo Windows builds without MinGW | Low–Medium (~35–70 MB) |
| **Wails v2 / v3** (`github.com/wailsapp/wails`) | Go backend + OS WebView (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux) | Rich modern HTML/TS/React UIs backed by Go logic, native menus, trays, and bindings | Ultra-low-RAM background tray utilities (<50 MB budget) where Chromium/WebView2 child processes add ~80–150 MB | Medium–High (WebView2 multi-process) |
| **WebView** (`github.com/webview/webview`) | Tiny C/C++ header/library wrapping WebView2 / WebKit / WebKitGTK (`webview.h`) | Minimal C/C++ or FFI hosts needing a single HTML5 surface + two-way JS bridge | Multi-window orchestration, systray, or complex native OS integrations (use Wails v3 instead) | Medium (OS WebView runtime) |
| **OS-Native (.NET WPF / Win32)** | Direct OS rendering + WinRT/Win32 APIs | Windows-only utilities requiring minimal idle RAM, `RegisterHotKey`, GDI `BitBlt`, and WinRT `Windows.Media.Ocr` | Cross-platform macOS/Linux distribution | Very Low (~31 MB framework-dep) |

---

## 2. Recommended Coding Patterns

### A. Fyne v2 Application Entry & Thread Safety (`fyne/app/app.go`)
Fyne runs a main-thread GL/driver loop (`a.driver.Run()`). Never mutate widget state directly from background goroutines without marshaling onto the Fyne UI thread via `fyne.Do(...)` (note `fyne/app/app.go` warns if `fyne.Do` migration hints are triggered):

```go
package main

import (
	"time"

	"fyne.io/fyne/v2"
	"fyne.io/fyne/v2/app"
	"fyne.io/fyne/v2/container"
	"fyne.io/fyne/v2/widget"
)

func main() {
	a := app.NewWithID("com.example.myapp")
	w := a.NewWindow("Desktop Utility")

	status := widget.NewLabel("Ready")
	btn := widget.NewButton("Run Task", func() {
		status.SetText("Working...")
		go func() {
			time.Sleep(300 * time.Millisecond)
			fyne.Do(func() {
				status.SetText("Completed")
			})
		}()
	})

	w.SetContent(container.NewVBox(status, btn))
	w.Resize(fyne.NewSize(420, 260))
	w.ShowAndRun()
}
```

### B. Wails v3 Service & Multi-Window Architecture (`wails/v3/pkg/application`)
Wails v3 uses `application.New(application.Options{...})` with typed Go services, embedded `embed.FS` assets, HTTP/IPC transport, and `WebviewWindow`:

```go
package main

import (
	"embed"
	"log"

	"github.com/wailsapp/wails/v3/pkg/application"
)

//go:embed all:frontend/dist
var assets embed.FS

func main() {
	app := application.New(application.Options{
		Name: "MyApp",
		Assets: application.AssetOptions{
			Handler: application.AssetFileServerFS(assets),
		},
	})

	app.Window.NewWithOptions(application.WebviewWindowOptions{
		Title:  "MyApp",
		Width:  1024,
		Height: 720,
	})

	if err := app.Run(); err != nil {
		log.Fatal(err)
	}
}
```

### C. WebView C/C++ Bridge & Main-Thread Dispatch (`webview/core/include/webview/api.h`)
Always marshal background calls onto the UI thread using `webview_dispatch` and initialize COM STA on Windows before embedding into an existing `HWND`:

```cpp
#include "webview/webview.h"

int main() {
    webview::webview w(false, nullptr);
    w.set_title("Minimal WebView Host");
    w.set_size(800, 600, WEBVIEW_HINT_NONE);
    w.bind("ping", [](const std::string &req) -> std::string {
        return R"({"ok":true})";
    });
    w.set_html("<h1>Hello from WebView</h1>");
    w.run();
    return 0;
}
```

---

## 3. Common Mistakes to Avoid

1. **Mutating Fyne widgets off the UI thread:** Always wrap background goroutine UI updates in `fyne.Do(func() { ... })`.
2. **Missing Fyne App ID:** Using `Preferences()` or `SecretPreferences()` with `app.New()` instead of `app.NewWithID(...)` triggers errors and falls back to unstable temporary IDs (`fyne/app/app.go`).
3. **Omitting `COINIT_APARTMENTTHREADED` on Win32 WebView2:** When passing a pre-existing `HWND` to `webview_create`, `CoInitializeEx(nullptr, COINIT_APARTMENTTHREADED)` is mandatory or WebView2 initialization fails.
4. **Assuming WebView2 is lightweight while hidden:** Keeping an active WebView2 instance open in a background tray app retains Chromium renderer/GPU child processes; destroy or defer creating the WebView window until the user opens the dashboard.
5. **Windows Cgo toolchain surprises:** Fyne and Cgo-enabled builds require GCC/MinGW-w64 on Windows (`fyne/README.md` notes first Windows compilation can take several minutes).

---

## 4. Reference Repositories & Licensing

- **Fyne** — https://github.com/fyne-io/fyne — **BSD 3-Clause License** (requires copyright notice and disclaimer retention in source/binary distributions).
- **Wails** — https://github.com/wailsapp/wails — **MIT License** (requires copyright and permission notice retention).
- **WebView** — https://github.com/webview/webview — **MIT License** (requires copyright and permission notice retention).
