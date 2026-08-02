# Stack85 Website

A clean, modern, minimalist marketing site for **Stack85**, a software company.
Black-and-white design, strong typography, smooth micro-interactions, fully responsive.

Built as a static site with **only HTML, CSS, and JavaScript**: no build process,
no dependencies, no frameworks.

## Structure

```
index.html   # all page content & sections
styles.css   # all styling (design tokens, layout, components, animations)
script.js    # menu toggle, scroll header, reveal-on-scroll
.nojekyll    # tells GitHub Pages to serve files as-is
```

## Sections

- Hero
- About Stack85
- Products, featuring **Velora** (https://velora.stack85.com)
- Philosophy
- Contact
- Footer

## Run locally

Just open `index.html` in a browser, or serve it:

```bash
npx serve .
# or
python -m http.server 8000
```

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Choose the branch (e.g. `main`) and `/ (root)` folder.
4. Save. The site will be live at `https://<user>.github.io/<repo>/`.

No build step is required. GitHub Pages serves the static files directly.

## Notes

- All fonts use a system stack (no external web-font requests) for fast first paint.
- Favicon is an inline SVG data URI (zero extra requests).
- Animations respect `prefers-reduced-motion`.
- Skip-to-content link and semantic landmarks for accessibility.