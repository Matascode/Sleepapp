# CLAUDE.md — Sleepapp

This file provides guidance for AI assistants (Claude and others) working in this repository. Keep it updated as the project evolves.

---

## Project Overview

**Sleepapp** is a lightweight, client-side sleep planning tool that helps users calculate how much sleep they will get based on their bedtime and fixed wake-up time.

- **Repository**: `Matascode/Sleepapp`
- **Deployment**: Static HTML — open `index.html` directly in any browser, or serve via any static file host (GitHub Pages, Netlify, etc.)
- **No build step, no dependencies, no server required.**

---

## Repository Structure

```
Sleepapp/
├── CLAUDE.md    # AI assistant guidance (this file)
├── index.html   # Entire application — HTML, CSS, and JS in one file
└── README.md    # Human-facing docs (add when ready)
```

---

## Technology Stack

| Layer      | Technology                        | Notes                                      |
|------------|-----------------------------------|--------------------------------------------|
| Markup     | HTML5                             | Semantic elements, `hidden` attribute      |
| Styling    | Plain CSS (embedded in `<style>`) | No framework; mobile-first                 |
| Logic      | Vanilla JavaScript (ES2017+)      | No transpilation needed                    |
| State      | `localStorage`                    | Persists wake-up time across sessions      |
| Build      | None                              | Single-file; ship `index.html` as-is       |

---

## Application Architecture

The app is a single `index.html` file with three logical sections:

### Views
- **Setup view** (`#setup-view`): Shown on first visit. User sets their recurring wake-up time, saved to `localStorage`.
- **Main view** (`#main-view`): Shown on subsequent visits. Displays the saved wake-up time and a bedtime picker. Calculates sleep duration live.

### Key Functions (`<script>` block)

| Function        | Purpose                                                    |
|-----------------|------------------------------------------------------------|
| `toMinutes()`   | Converts `"HH:MM"` string to total minutes from midnight   |
| `formatTime()`  | Converts `"HH:MM"` (24h) to `"h:MM AM/PM"` (12h) display  |
| `calcSleep()`   | Computes duration in minutes; handles overnight sleep      |
| `showMain()`    | Switches to main view and resets result state              |
| `showSetup()`   | Switches back to setup view                                |
| `updateResult()`| Called on every bedtime input change; renders color-coded result |

### Sleep Quality Thresholds

| Duration       | Color  | Class    | Message                              |
|----------------|--------|----------|--------------------------------------|
| >= 7 hours     | Green  | `.green` | "Great sleep — you're all set!"      |
| 5–7 hours      | Yellow | `.yellow`| "Decent, but could be more."         |
| < 5 hours      | Red    | `.red`   | "Too little — try going to bed earlier." |

### LocalStorage Key

```
sleepapp_wakeup   →   "HH:MM"  (e.g. "07:00")
```

---

## Development Guidelines

### Making Changes

1. Open `index.html` in a browser via a local file or a simple server:
   ```bash
   # Python 3
   python3 -m http.server 8080
   # Node (npx)
   npx serve .
   ```
2. Edit `index.html` directly — CSS is in `<style>`, JS in `<script>`.
3. Reload the browser to see changes. No build step needed.

### Coding Conventions

- **No external dependencies.** Keep the app self-contained in one file.
- **Mobile-first CSS.** Use `dvh` units, large touch targets (min 44px), and fluid widths.
- **Vanilla JS only.** No jQuery, React, or any framework.
- **No inline event handlers.** Attach listeners via `addEventListener`.
- **Time strings** are always `"HH:MM"` (the native `<input type="time">` format).
- **Comments** are used to delineate logical sections (Helpers, Render, Events, Init).

### Accessibility

- Use semantic HTML (`<label for="...">`, `<button>`, etc.)
- Ensure all interactive elements are keyboard-reachable.
- Color-coded results must not rely on color alone; always include a text label.

---

## Testing

There is currently no automated test suite. To manually verify correctness:

| Scenario                          | Steps                                         | Expected                              |
|-----------------------------------|-----------------------------------------------|---------------------------------------|
| First visit (no localStorage)     | Open in a fresh private/incognito tab          | Setup view shown                      |
| Save wake-up time                 | Enter a time, click "Save wake-up time"        | Main view shown with formatted time   |
| Overnight sleep calculation       | Set wake=07:00, bed=23:00                      | Shows 8h                              |
| Same-day short sleep              | Set wake=07:00, bed=05:00                      | Shows 2h (red)                        |
| Edit wake-up time                 | Click "Edit" link on main view                 | Returns to setup view                 |
| Persistence across reload         | Save wake-up time, close tab, reopen           | Main view shown directly              |
| Live update on bedtime change     | Adjust bedtime slider                          | Result updates without button click   |

---

## Deployment

The app requires no server. Deployment options:

- **GitHub Pages**: Push to `main`, enable Pages in repo settings → serves `index.html` at root.
- **Netlify / Vercel**: Drag-and-drop the `index.html` or connect the repo; no build command needed.
- **Local**: Open `index.html` directly in any modern browser.

---

## Future Considerations

If the project grows beyond a single file, consider:

- **Splitting** into `index.html`, `style.css`, `app.js`.
- **Adding a PWA manifest** (`manifest.json`) and service worker for offline support and "Add to Home Screen".
- **Alarm / notification support** using the Web Notifications API or a native wrapper.
- **Sleep history** — store multiple nights in `localStorage` and show a weekly chart.
- **Dark mode** — respect `prefers-color-scheme` media query.

When adopting a framework, update the Technology Stack table and Development Setup section accordingly.
