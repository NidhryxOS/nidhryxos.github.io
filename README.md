# Nidhryx OS — Website

The official website for **Nidhryx OS**, an independent Arch Linux-based distribution in development.

**Website:** https://nidhyrxos.github.io/  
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

- `index.html` — site structure, metadata and content
- `styles.css` — responsive layout and visual system
- `script.js` — mobile navigation and footer year
- `assets/nidhryx-emblem.svg` — vector project emblem
- `.github/workflows/pages.yml` — Pages deployment

The desktop, About and lock-screen visuals are interface studies built with HTML and CSS. They are design concepts, not screenshots of a finished release.

## Project status

Nidhryx OS is under development. There is no public ISO download yet.
