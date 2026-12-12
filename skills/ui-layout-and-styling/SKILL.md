---
name: ui-layout-and-styling
description: >-
  Guides responsive UI layout engines and declarative styling systems across Fyne Layout,
  Lipgloss v2, Termui v3 Grid, and Lazygit boxlayout/theme tokens. Use when structuring
  multi-pane windows, sidebars, grids, or dark/light theme token systems.
---

# UI Layout & Styling Skill

Use this skill when building responsive desktop or terminal layouts, designing dark/light token palettes, or composing multi-pane interfaces.

---

## 1. Layout Engines Compared

| Toolkit | Layout Model | Best Use Case |
| --- | --- | --- |
| **Fyne (`fyne/layout`)** | `MinSize(objects)` + `Layout(objects, size)`: `BorderLayout`, `VBox`/`HBox`, `GridLayout`, `FormLayout`, `StackLayout` | Resizable desktop apps with fixed sidebars/toolbars (`BorderLayout`) + scrollable center content |
| **Lipgloss v2 (`charm.land/lipgloss/v2`)** | CSS-box-model styles (`Padding`, `Margin`, `Border`, `Width`, `Align`) + `JoinHorizontal` / `JoinVertical` / `Place` | Declarative TUI cards, sidebars, status bars, and responsive terminal views |
| **Termui v3 (`termui/grid.go`)** | Proportional ratio tree: `grid.Set(ui.NewRow(ratio, ui.NewCol(ratio, widget)...))` | Full-screen proportional TUI monitoring dashboards |
| **Lazygit (`boxlayout` + `pkg/theme`)** | Declarative split-box layout rules calculating pane rects from terminal dimensions + priority weights | Complex multi-panel IDE/Git TUI layouts with collapsible/focused panes |

---

## 2. Recommended Styling & Token Architecture

1. **Three-tier semantic color tokens (matching Stitch + Lazygit `pkg/theme`):**
   Define semantic tokens (`Background`, `Surface`, `Surface2`, `Primary`, `OnPrimary`, `PrimarySoft`, `Ink`, `Ink2`, `Line`, `Success`, `Warning`, `Danger`) in theme dictionaries/structs so switching Dark ↔ Light themes swaps a single resource dictionary cleanly.
2. **Lipgloss v2 CSS-like Box Styling + Adaptive Colors (`lipgloss/style.go`):**
   ```go
   cardStyle := lipgloss.NewStyle().
       Background(lipgloss.Color("#1A1C1F")).
       Foreground(lipgloss.Color("#EFF1F4")).
       Border(lipgloss.RoundedBorder()).
       BorderForeground(lipgloss.Color("#32353A")).
       Padding(1, 2)
   ```
3. **Fyne `BorderLayout` for Persistent Sidebar + Header + Workspace (`fyne/layout/borderlayout.go`):**
   Pass `top`, `bottom`, `left`, `right` objects to `container.NewBorder(header, footer, sidebar, nil, workspace)`—Fyne measures `MinSize()` of each edge and gives the remaining center area to `workspace` automatically.
4. **Termui v3 Proportional Grid (`termui/grid.go`):**
   ```go
   grid := ui.NewGrid()
   termWidth, termHeight := ui.TerminalDimensions()
   grid.SetRect(0, 0, termWidth, termHeight)
   grid.Set(
       ui.NewRow(1.0/2, ui.NewCol(1.0/2, widgetA), ui.NewCol(1.0/2, widgetB)),
       ui.NewRow(1.0/2, ui.NewCol(1.0, widgetC)),
   )
   ```

---

## 3. Common Mistakes to Avoid

1. **Hardcoding pixel widths without scroll containers:** Always wrap main workspaces in a `ScrollViewer` / `Scroll` container and set reasonable `MinWidth`/`MinHeight` so smaller desktop resolutions remain usable.
2. **Duplicating hex colors inline across views:** Centralize all colors in theme dictionaries (`ThemeDark` / `ThemeLight`) rather than scattering hex literals.
3. **Forgetting `Width`/`Height` resize handling in TUIs:** In Bubble Tea (`tea.WindowSizeMsg`) and Termui (`ui.ResizeEvent`), always recalculate layout dimensions on terminal resize.

---

## 4. Reference Repositories & Licensing

- **Fyne** (`layout/`) — https://github.com/fyne-io/fyne — **BSD 3-Clause License**
- **Lipgloss v2** (`style.go`, `join.go`, `borders.go`) — https://github.com/charmbracelet/lipgloss — **MIT License**
- **Termui v3** (`grid.go`, `block.go`) — https://github.com/gizak/termui — **MIT License**
- **Lazygit** (`pkg/theme/`, `boxlayout`) — https://github.com/jesseduffield/lazygit — **MIT License**
