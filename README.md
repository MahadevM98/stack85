# Stack85 | Company Website

A modern, colorful, premium company website for **Stack85**, built with plain HTML, CSS, and JavaScript. No frameworks, no build tools, no backend. Just fast, accessible, beautifully designed static files.

## ✨ Features

- **Hero** with animated gradient orbs, floating shapes, and counters
- **About** with concise, authentic copy
- **Products** showcase featuring **Velora** (designed to scale with future products)
- **Why Stack85** | five guiding principles on a premium dark section
- **Contact** with a clean email CTA
- Responsive, mobile-first layout that adapts from phones to large desktops
- Smooth scroll-reveal animations, hover lift, glassmorphism, gradient text
- Accessibility: skip link, focus states, reduced-motion support, semantic markup
- SEO: meta tags, Open Graph, Twitter cards, JSON-LD structured data, sitemap, robots.txt
- Custom 404 page

## 📁 Structure

```
Stack85/
├── index.html
├── 404.html
├── css/
│   └── styles.css
├── js/
│   └── main.js
├── assets/
│   ├── favicon.svg
│   └── og-image.svg
├── images/            (add raster imagery here)
├── robots.txt
├── sitemap.xml
└── README.md
```

## 🚀 Deploy to GitHub Pages

1. Create a new repository (e.g. `stack85`) and push these files to the default branch (`main` or `master`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the branch (e.g. `main`) and the `/ (root)` folder.
5. Save. Your site will be live at `https://<your-username>.github.io/stack85/` within a minute.

> **Project-page note:** When hosted at a sub-path (`/stack85/`), all links in this
> project use **relative paths** (`css/styles.css`, `assets/favicon.svg`, `#about`,
> etc.) so navigation and assets work correctly out of the box. Before launch, update
> the canonical URL, Open Graph URL, and sitemap/robots entries in `index.html`,
> `sitemap.xml`, and `robots.txt` to your final domain.

## 🌐 Custom Domain (optional)

1. In **Settings → Pages → Custom domain**, enter your domain (e.g. `stack85.com`).
2. Add a `CNAME` record pointing to `<your-username>.github.io` (or an `A` record set for apex domains).
3. Enable **Enforce HTTPS**.

Update the canonical/sitemap URLs in `index.html`, `sitemap.xml`, and `robots.txt` to match.

## 🛠 Local Preview

No build step required. For best results (correct relative paths), serve the folder over HTTP:

```bash
# Python
python -m http.server 8000
# or Node
npx serve
```

Then open `http://localhost:8000`.

## 🧩 Editing

- **Add a product:** duplicate a `.product-card` block in `index.html` under `.product-grid`.
- **Change colors:** edit the CSS custom properties at the top of `css/styles.css` (`:root`).
- **Update copy:** edit the HTML directly. Content lives inline, no templating layer.

## ♿ Accessibility & Performance

- Semantic HTML, ARIA labels, skip link, visible focus rings
- `prefers-reduced-motion` disables animations
- Lightweight vanilla JS (~2 KB), IntersectionObserver-based reveal
- System + Google Fonts with `preconnect`

---

© Stack85. Designed & built with care.