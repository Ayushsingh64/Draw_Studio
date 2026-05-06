# Draw_Studio
# ✦ DrawStudio

**DrawStudio** is a professional, zero-dependency drawing application that runs entirely in a single HTML file — no installation, no build step, no server required. Just open it in any modern browser and start drawing.

---

## 📸 Overview

DrawStudio provides a Photoshop-inspired dark-mode UI with a left toolbar, right settings panel, layer management, a status bar, and a smooth canvas experience — all packed into one self-contained `index.html`.

---

## ✨ Features

### 🎨 Drawing Tools
| Tool | Shortcut | Description |
|------|----------|-------------|
| Pen | `P` | Smooth pressure-like freehand line |
| Brush | `B` | Soft freehand brush strokes |
| Eraser | `E` | Erase pixels on the active layer |
| Rectangle | `R` | Draw filled or stroked rectangles |
| Ellipse | `O` | Draw filled or stroked ovals/circles |
| Line | `L` | Draw straight lines |
| Arrow | `A` | Draw directional arrows |
| Text | `T` | Click canvas → type → Enter to commit |
| Fill (Bucket) | `F` | Flood-fill a region with the active color |
| Eyedropper | `I` | Pick any color from the canvas |

### 🖌️ Brush Controls
- **Size** — 1 px to 100 px (use `[` / `]` to step)
- **Opacity** — 1% to 100%
- **Style** — Round, Square, Calligraphy

### 🗂️ Layers
- Add unlimited layers
- Toggle layer visibility (👁)
- Delete individual layers
- Live thumbnail previews
- Active layer highlighted in header tabs

### 🔤 Text Tool
- Choose from 7 font families (Syne, DM Mono, Georgia, Arial, Times New Roman, Courier New, Impact)
- Font size 8 px – 120 px
- **Bold** and *Italic* toggles
- Click anywhere on the canvas to place a text box; press **Enter** to commit to canvas

### 🌈 Color
- 36-swatch quick-access palette
- Foreground & background color pickers
- Custom background: White / Black / Transparent / Custom hex

### 🔍 Zoom & Grid
- Zoom In / Out / Reset (`+` / `-` / `0`)
- Mouse-wheel zoom on canvas
- Toggle dot grid overlay (`G`)

### ↩ Undo / Redo
- Multi-step undo (`Ctrl+Z`) and redo (`Ctrl+Y`)
- Per-layer history stack

### 📤 Export
| Format | Options |
|--------|---------|
| PNG | 1×, 2×, 4× resolution |
| JPEG | Standard quality |
| WebP | Modern compressed format |
| Quick Save | `Ctrl+S` → exports 1× PNG instantly |

### 📱 Responsive
- Fully works on mobile and tablet
- Sidebar collapses to a slide-over panel on narrow screens (`≤ 768 px`)
- Touch drawing supported via Pointer Events API

---

## 🚀 Getting Started

No installation required. Just open the file:

```bash
# Option 1 — directly in browser
open index.html

# Option 2 — serve locally (recommended for consistent behavior)
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080` in your browser.

---

## ⌨️ Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Pen | `P` |
| Brush | `B` |
| Eraser | `E` |
| Rectangle | `R` |
| Ellipse | `O` |
| Line | `L` |
| Arrow | `A` |
| Text | `T` |
| Fill | `F` |
| Eyedropper | `I` |
| Toggle Grid | `G` |
| Undo | `Ctrl + Z` |
| Redo | `Ctrl + Y` |
| Quick Save (PNG) | `Ctrl + S` |
| Brush Size −2 | `[` |
| Brush Size +2 | `]` |
| Zoom In | `+` or `=` |
| Zoom Out | `-` |
| Zoom Reset | `0` |
| Cancel Text | `Escape` |

---

## 🗂️ Project Structure

```
drawstudio/
├── index.html        ← Entire application (HTML + CSS + JS)
└── README.md         ← This file
```

All styles, logic, and markup live inside `index.html`. There are no external dependencies, npm packages, or build tools required.

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 Canvas API | Multi-layer drawing surface |
| Pointer Events API | Mouse + touch + stylus input |
| CSS Custom Properties | Design token theming |
| Vanilla JavaScript (ES6+) | All application logic |
| Google Fonts | Syne + DM Mono typefaces |

---

## 🌐 Browser Support

| Browser | Status |
|---------|--------|
| Chrome / Edge 88+ | ✅ Fully supported |
| Firefox 78+ | ✅ Fully supported |
| Safari 14+ | ✅ Fully supported |
| Mobile Chrome / Safari | ✅ Touch supported |

---

## 📄 License

MIT — free to use, modify, and distribute.

---

> Built with ❤️ — DrawStudio v4
