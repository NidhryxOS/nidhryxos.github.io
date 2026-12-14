# Nidhryx OS — Website

The official website for **Nidhryx OS**, an independent Arch Linux-based distribution in development.

**Website:** https://nidhryxos.github.io/  
**Repository:** https://github.com/NidhyrxOS/nidhyrxos.github.io

## Preview locally

Open `index.html`, or run a local server from the repository root:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## GitHub Pages

The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. In **Settings → Pages**, choose **GitHub Actions** as the deployment source. Pushes to `main` trigger deployment.

## Project files

- `index.html` — page structure, metadata and content
- `styles.css` — responsive layout and liquid-glass visual system
- `script.js` — mobile navigation and footer year
- `assets/nidhryx-emblem.webp` — supplied Nidhryx dragon-serpent emblem
- `assets/interface-showcase.webp` — supplied desktop, About and lock-screen concept board
- `.github/workflows/pages.yml` — Pages deployment

The emblem is used as the sole Nidhryx brand mark. The interface showcase is a visual design reference, not evidence of a finished or released desktop.

## Project status

Nidhryx OS is under development. There is no public ISO download yet.
