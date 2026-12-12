---
name: desktop-ui-components
description: >-
  Provides implementation patterns for reusable desktop and terminal UI components
  including widgets, data bindings, dialogs, tables, trees, and rich text blocks across
  Fyne, Wails, Lipgloss v2, and Termui v3. Use when building interactive UI component libraries.
---

# Modern Desktop & Terminal UI Components Skill

Use this skill when building reusable UI components—buttons, forms, tables, lists, trees, dialogs, status badges, and dashboard cards—across desktop GUIs (**Fyne**, **Wails**) or terminal UIs (**Lipgloss v2**, **Termui v3**).

---

## 1. Component Strategy by Target Surface

- **Desktop Native Widgets (Fyne `widget/` + `data/binding/`):** Use Fyne's bound widgets (`NewLabelWithData`, `NewEntryWithData`, `NewListWithData`) to decouple state updates from widget rendering.
- **Desktop Web Components (Wails v3):** Render custom UI designs (e.g., Tailwind/HTML/React components) inside `WebviewWindow` while exposing typed Go methods via Wails service bindings.
- **Structured TUI Components (Lipgloss v2 `table/`, `list/`, `tree/`):** Use `charm.land/lipgloss/v2` built-in `table`, `list`, and `tree` subpackages for crisp, ANSI-safe tables, bulleted lists, and file/git trees.
- **TUI Monitoring Widgets (Termui v3 `widgets/`):** Use `github.com/gizak/termui/v3/widgets` (`BarChart`, `Gauge`, `Sparkline`, `Plot`, `Table`, `Tabs`, `Tree`) when building telemetry or resource-monitor dashboards.

---

## 2. Implementation Examples

### A. Fyne Data-Bound Component Pattern (`fyne/data/binding` + `fyne/widget`)
Bind models directly to UI controls instead of manually pushing strings into multiple labels:

```go
text := binding.NewString()
_ = text.Set("OCR Complete")

statusLabel := widget.NewLabelWithData(text)
editor := widget.NewMultiLineEntry()
editor.Bind(text) // Two-way binding between editor and label
```

### B. Lipgloss v2 Styled Table Component (`lipgloss/table`)
```go
import (
	"charm.land/lipgloss/v2"
	"charm.land/lipgloss/v2/table"
)

t := table.New().
	Border(lipgloss.RoundedBorder()).
	BorderStyle(lipgloss.NewStyle().Foreground(lipgloss.Color("#32353A"))).
	Headers("CAPTURE", "WORDS", "STATUS").
	Row("Capture_142205.png", "342", "Copied").
	Row("Capture_110512.png", "512", "Copied")
```

### C. Termui v3 Dashboard Gauge & Paragraph (`termui/widgets`)
```go
import (
	ui "github.com/gizak/termui/v3"
	"github.com/gizak/termui/v3/widgets"
)

g := widgets.NewGauge()
g.Title = "Idle Memory Budget"
g.Percent = 32
g.BarColor = ui.ColorGreen
```

---

## 3. Recommended Coding Patterns

1. **Separate presentation models from domain structs:** Follow Lazygit's `pkg/gui/presentation/` pattern—transform raw domain records into display view-models (`Title`, `Subtitle`, `Badge`, `StatusColor`) before rendering.
2. **Use `MinSize()` and `Refresh()` discipline in custom Fyne widgets:** Always implement `CreateRenderer() fyne.WidgetRenderer` cleanly and call `w.Refresh()` only when visible state changes.
3. **Include explicit states on every interactive component:** Implement default, hover, active/pressed, disabled, loading, empty, and error states consistently.
4. **Never bake hardcoded terminal escape codes:** Let Lipgloss v2 handle color profile downsampling (`TrueColor` → `ANSI256` → `ANSI16` → `Ascii`).

---

## 4. Common Mistakes to Avoid

- Mixing business logic (HTTP/DB/OCR calls) directly inside button click closures or TUI cell renderers.
- Creating new `lipgloss.Style` objects inside hot per-frame loops; define reusable package-level or theme-struct styles once.
- Using Termui v3 for complex form editing (Termui is optimized for read-only dashboards; use Bubble Tea + Bubbles for interactive text inputs).

---

## 5. Reference Repositories & Licensing

- **Fyne** — https://github.com/fyne-io/fyne — **BSD 3-Clause License**
- **Wails** — https://github.com/wailsapp/wails — **MIT License**
- **Lipgloss** — https://github.com/charmbracelet/lipgloss — **MIT License**
- **Termui** — https://github.com/gizak/termui — **MIT License**
- **Lazygit** — https://github.com/jesseduffield/lazygit — **MIT License**
