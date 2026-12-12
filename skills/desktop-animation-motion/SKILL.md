---
name: desktop-animation-motion
description: >-
  Guides lightweight, frame-driven desktop and terminal UI animations using easing curves,
  lifecycle Start/Stop controls, and Bubble Tea v2 tick commands without continuous background
  CPU burn. Use when adding transitions, progress motion, or toast auto-dismiss animations.
---

# Desktop Animation & Motion Skill

Use this skill when implementing UI transitions, hover/active states, selection indicators, or terminal spinner/progress animations while keeping idle CPU usage at **0%**.

---

## 1. Core Rule: Zero Idle Background Animations

From `fyne/animation.go` and `bubbletea/tea.go`:
- **Never run an active ticker or render loop when nothing is animating.**
- Register animations strictly for the duration of a transition (`Start()`), and ensure completion or window hide immediately calls `Stop()` so idle CPU drops back to `0%`.
- Keep state-change transitions snappy (`80–180 ms`, ease-out) for desktop productivity tools so animations never delay user input or `Ctrl + V` workflows.

---

## 2. Fyne Animation Curves & Lifecycle (`fyne/animation.go`)

Fyne models animations cleanly as a pure timeline mapping `[0.0 .. 1.0]` through an `AnimationCurve` into a `Tick(float32)` callback:

```go
anim := fyne.NewAnimation(160*time.Millisecond, func(progress float32) {
	// progress is eased according to anim.Curve (0.0 -> 1.0)
	card.Move(fyne.NewPos(0, 12*(1-progress)))
	card.Refresh()
})
anim.Curve = fyne.AnimationEaseOut
anim.Start()
```

Built-in curve math verified in `fyne/animation.go`:
- `AnimationLinear(v) = v`
- `AnimationEaseIn(v) = v * v`
- `AnimationEaseOut(v) = v * (2 - v)`
- `AnimationEaseInOut(v)` = quadratic ease-in for `v <= 0.5`, mirrored quadratic ease-out for `v > 0.5`.

---

## 3. Bubble Tea v2 Non-Blocking Tick Pattern (`bubbletea/commands.go`)

In Elm-style TUIs, animations run via one-shot `tea.Tick` commands that emit a typed `Msg` only while `m.animating == true`:

```go
type tickMsg time.Time

func tickCmd() tea.Cmd {
	return tea.Tick(16*time.Millisecond, func(t time.Time) tea.Msg {
		return tickMsg(t)
	})
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
	switch msg := msg.(type) {
	case tickMsg:
		if !m.animating {
			return m, nil // Stops loop completely -> 0% idle CPU
		}
		m.stepAnimation()
		return m, tickCmd()
	}
	return m, nil
}
```

---

## 4. Common Mistakes to Avoid

1. **Leaving `AnimationRepeatForever` or `tea.Tick` running when minimized to tray:** Always pause/stop animations when the window hides (`Hide()`).
2. **Animating layout properties instead of lightweight transforms/positions:** Expensive layout recalculations per frame cause stutter; animate opacity, offset, or canvas primitives.
3. **Blocking the user's capture or clipboard copy with an entrance animation:** Run capture, OCR, and clipboard writes synchronously/asynchronously *first*, then show non-blocking visual feedback.

---

## 5. Reference Repositories & Licensing

- **Fyne** (`animation.go`, `canvas/`) — https://github.com/fyne-io/fyne — **BSD 3-Clause License**
- **Bubble Tea v2** (`tea.go`, `commands.go`) — https://github.com/charmbracelet/bubbletea — **MIT License**
