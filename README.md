# Nidhryx OS — Website

The official Nidhryx OS project website. A small, dependency-free GitHub Pages site built with plain HTML, CSS and JavaScript.

**Live site:** https://nidhyrxos.github.io/  
**Repository:** https://github.com/NidhyrxOS/nidhyrxos.github.io

## Preview locally

Open `index.html` directly, or start a local server from the repository root:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

The repository includes a GitHub Actions workflow in `.github/workflows/pages.yml`. In GitHub, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**. Pushes to `main` will then publish the static site.

## Site structure

- `index.html` — page content and metadata
- `styles.css` — responsive visual system
- `script.js` — small-screen navigation and footer year
- `assets/` — Nidhryx emblem and desktop concept images

## Project status

The site describes Nidhryx OS as a work in progress. The screenshots are visual concepts, not screenshots of a finished or released distribution. There is no public ISO download linked at this stage. Update the project status and imagery as implementation progresses.
