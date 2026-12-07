# Haishoku Jiten (配色辞典) — Sanzo Wada Color Combinations & Live UI Sandbox

An interactive, single-file web application showcasing all **348 color combinations** from Japanese artist and costume designer Sanzo Wada's *A Dictionary of Color Combinations* (*Haishoku Jiten* / *Haishoku Sōkan*, 1933–1934) as live, WCAG-aware UI themes.

---

## ✨ Features

* **Complete 348-Palette Catalog:** Dynamically loads all 159 archival colors from the MIT-licensed dataset and groups them into Palettes **#1 – #120** (2-color), **#121 – #240** (3-color), and **#241 – #348** (4-color) with HEX, RGB, and CMYK values.
* **Scoped Live UI Sandbox:** Preview any palette strictly inside an isolated UI sandbox without altering the outer explorer interface.
* **Interactive Layout Builder:** Add, reorder (`↑`/`↓`), or remove **Header**, **Body**, **Feature Box**, and **Accent Banner** elements, load quick layout presets (*Landing Hero*, *Editorial Article*, *Feature Showcase*), and edit any text inline via `contenteditable`.
* **Automatic WCAG Contrast Calculation:** Computes relative luminance in real time to pair every background (`--sb-bg`), elevated surface (`--sb-surface`), and accent (`--sb-accent`, `--sb-accent-2`) with readable ink and live contrast ratio badges.
* **Role Cycling & Stepper Navigation:** Rotate colors across background, surface, and accent roles, or step sequentially through palettes (`← Prev` / `Next →` or keyboard arrow keys).
* **Search, Filters & Favorites:** Filter by swatch count (`2`, `3`, or `4` colors), search by palette number, color name, or hex code, and save favorite combinations in `localStorage`.
* **1-Click Code Exports:** Copy individual hex codes, raw JSON palette arrays, or ready-to-use `:root` CSS custom properties directly to your clipboard.
* **Single-File Architecture:** Zero build steps or external frameworks—runs natively in a single `index.html` file ready for GitHub Pages or Neocities.

---

## 🚀 Quick Start

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/sahio2803/haishoku-jiten.git](https://github.com/sahio2803/haishoku-jiten.git)
   ```
2. Open `index.html` directly in any modern web browser, or deploy the single file to **GitHub Pages** or **Neocities**.

---

## 🎨 How Scoped Theming Works

Theme previews are isolated to `#sandboxCanvas` using scoped CSS custom properties so the surrounding explorer remains untouched:

```css
#sandboxCanvas {
  --sb-bg: #161618;
  --sb-surface: #222226;
  --sb-accent: #f97316;
  --sb-accent-2: #38bdf8;
  --sb-text: #f4f4f5;
  --sb-surface-text: #f4f4f5;
  --sb-accent-text: #111111;
  --sb-border: rgba(255, 255, 255, 0.16);
}
```

---

## 📚 Data & Attribution

* **Color Combinations:** Based on Sanzo Wada's public-domain 1933–1934 publication *Haishoku Sōkan*.
* **Open-Source Dataset:** Fetches color definitions from [`mattdesl/dictionary-of-colour-combinations`](https://github.com/mattdesl/dictionary-of-colour-combinations) (MIT License) via jsDelivr CDN with GitHub Raw fallback.

---

## 👤 Author

**Sahil Gupta** (`sahio2803`)
* **Website:** [sahio2803.neocities.org](https://sahio2803.neocities.org)
* **GitHub:** [github.com/sahio2803](https://github.com/sahio2803)

---

## 📄 License

This project's source code is open-source under the **MIT License**. Color combination data is sourced from the MIT-licensed `dictionary-of-colour-combinations` dataset based on Sanzo Wada's public-domain 1930s work.
