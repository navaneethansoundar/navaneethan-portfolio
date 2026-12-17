# Navaneethan Soundararajan — Portfolio Website

A responsive, single-page professional portfolio built with HTML, CSS and vanilla JavaScript. Designed for GitHub Pages.

## Files

- `index.html` — page structure and portfolio content
- `style.css` — layout, colours, responsive styling and visual design
- `script.js` — mobile navigation, active navigation state and footer year
- `assets/hero-japan.svg` — lightweight custom Japan-inspired hero illustration
- `assets/favicon.svg` — browser tab icon
- `assets/resume.pdf` — your resume PDF (if included)

## Before publishing

1. Check all contact details and LinkedIn URL.
2. Confirm the exact MetLife end date. The current entry uses `December 2026` provisionally.
3. Confirm the public-facing employer name `TEKsystems`. The employment document provided for the AXA assignment names Allegis Group Japan KK as employer and AXA Life Insurance Co., Ltd. as the receiving company; this website follows your instruction to display TEKsystems (Client: AXA Japan).
4. Replace `assets/resume.pdf` with your latest approved PDF resume.
5. Review whether client names and project details are permitted under your confidentiality obligations before publishing.

## Run locally

Open `index.html` in a browser. For a local development server, use VS Code Live Server or run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Upload all files and folders to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for the deployment and open the Pages URL shown in Settings → Pages.

No build step or paid hosting is required.

## Customization

- Main colours are at the top of `style.css` under `:root`.
- Replace the hero illustration at `assets/hero-japan.svg` if you prefer a photograph.
- Update content directly in `index.html`.
