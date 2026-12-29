# Sheik Abdullah MD Tanzil — Portfolio Website

A fast, zero-dependency, accessible static portfolio website built from your CV.

## Files

- `index.html` — **Self-contained** portfolio file (all CSS and JavaScript are inlined so it renders properly in IDE HTML previews, local double-click, and static hosting)
- `styles.css` — Standalone source copy of the stylesheet (light/dark themes, responsive layout, print CV view)
- `script.js` — Standalone source copy of the interactive JS:
  - **Multilingual Switcher (`EN` | `বাংলা` | `日本語`)** with `Noto Sans Bengali` & `Noto Sans JP` typography, persisted in `localStorage`, and integrated into the header, mobile drawer, and `⌘K` palette
  - **Role Lens Switcher** (`Project & Scrum`, `Ops & Executive VA`, `AI Data QA & SLA`) that tailors hero copy, highlights, and brief defaults
  - **24-Hour Time-Zone Overlap Planner** comparing ET/CT/MT/PT against Dhaka (BST) with a clickable heatmap and one-click brief prefill
  - **Command Palette (`Ctrl+K` / `⌘K`)** for instant keyboard navigation and actions
  - **Toolkit Quick-Filter Pills**, experience search bar, connected timeline rail, and expand/compact role toggles
  - Cursor spotlight cards, scroll progress bar, KPI count-up animations, light/dark themes, toast notifications, copy-to-clipboard buttons, and zero-backend `mailto:` brief composer

## Preview Locally

1. Open `index.html` directly in any browser, **or**
2. Serve locally with Python/Node if you prefer:
   ```powershell
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Free Deployment Options

- **GitHub Pages:** Create a repository, push `index.html`, `styles.css`, and `script.js`, then enable **Settings → Pages → Deploy from branch (`main`, `/root`)**.
- **Netlify Drop:** Drag and drop the `tanzil-portfolio` folder onto [app.netlify.com/drop](https://app.netlify.com/drop) for an instant live URL.
- **Cloudflare Pages / Vercel:** Connect the repository and deploy with **no build command** and output directory `/`.

## Suggested Next Upgrades

- Add a downloadable `resume.pdf` file and link it beside **Print CV View**.
- Add sanitized work samples / case studies (e.g., an anonymized Project Charter, WBS template, GoHighLevel funnel diagram, or QA pacing sheet screenshot).
- Add a professional headshot in the hero card or header if desired.
- Connect the contact form to Formspree / Web3Forms if you want in-page submissions without opening the visitor's email app.
