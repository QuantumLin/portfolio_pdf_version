# Portfolio — PDF Version

A print-ready, 4-page portrait **DIN A4** portfolio built with plain HTML and CSS (no build step or dependencies). It serves as the offline PDF companion to my [web portfolio](https://quantumlin.github.io/portfolio/).

## Pages

| Page | Content |
| --- | --- |
| **1** | Cover with header, avatar, contact links, short **About** section, and grouped **Tech Stack** |
| **2** | **Planet X & SPHEREx** (2026) — NASA Space Apps Challenge web tool (split text + screenshots) |
| **3** | **Portfolio Website** (2026) — React & Tailwind CSS one-page web portfolio with GitHub Pages CI/CD |
| **4** | **WrapupCreator** (2025) — Internal AI ticket summarization tool at Heidler Strichcode GmbH (architecture & action pipeline diagrams) |

## Preview & Export to PDF

1. Open `index.html` in a Chromium-based browser (Chrome or Edge).
2. Press `Ctrl + P` (`Cmd + P` on macOS) and choose **Save as PDF**.
3. Use these print settings:
   - **Paper size:** `A4`
   - **Layout:** `Portrait`
   - **Margins:** `None`
   - **Scale:** `Default` (`100%`)
   - **Background graphics:** `Enabled`

## Project Structure

```text
.
├── index.html          # 4-page A4 portfolio markup
├── style.css           # Print layout, colors, typography, and section styles
└── assets/
    ├── fonts/          # Self-hosted fonts (Outfit 600, Google Sans 400/500/600)
    ├── icons/          # Tech stack and contact icons (SVG / PNG)
    └── images/         # Avatar, decorative SVGs, and project visuals
```

## Customization

- **Colors:** Defined centrally in `:root` at the top of [`style.css`](style.css).
- **Fonts:** Loaded locally from `assets/fonts/` (`Outfit` and `GoogleSans`), so no external requests are required.
- **Page size:** Controlled by `@page { size: A4; margin: 0; }` and `.page` (`210mm × 296.8mm`, leaving a `0.2mm` buffer to avoid trailing blank pages on PDF export).

## Related

- Live web portfolio: [quantumlin.github.io/portfolio](https://quantumlin.github.io/portfolio/)
- Web portfolio repository: [github.com/QuantumLin/portfolio](https://github.com/QuantumLin/portfolio)
