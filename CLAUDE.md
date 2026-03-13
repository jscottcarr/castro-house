# Castro de Cepeda House — GitHub Pages Site

## What This Is
A single-page static site to share photos of a stone farmhouse property in Castro de Cepeda, León, Spain with family. Hosted on GitHub Pages.

## Project Structure
```
castro-house/
├── CLAUDE.md          # This file
├── README.md          # Repo readme
├── index.html         # The entire site (single file, self-contained)
└── photos/            # Exported photos from Apple Photos
    ├── castro-1.jpg
    ├── castro-2.jpg
    ├── ...
```

## Photo Setup
The owner exports photos from Apple Photos using File → Export → Export Unmodified Originals with "Sequential" numbering and prefix `castro`. This produces `castro-1.jpg`, `castro-2.jpg`, etc. in album order.

The `index.html` file loads images from `photos/` using sequential filenames. The `PHOTO_COUNT` constant at the top of the `<script>` block controls how many photos to load. Update this number after adding photos.

## Design Intent
- **Audience**: Family members receiving a link to see the house
- **Tone**: Warm, editorial, understated. Stone and earth. Not flashy.
- **Gallery**: Slideshow with prev/next arrow navigation, photo counter
- **Content**: Brief history of Castro de Cepeda and the La Cepeda region, Google Maps link
- **Tech**: Single HTML file, no build step, no dependencies beyond Google Fonts CDN

## Deployment
1. Create GitHub repo (e.g. `castro-house`)
2. Push all files including the `photos/` directory
3. Settings → Pages → Source: Deploy from branch `main`, folder `/ (root)`
4. Site goes live at `https://<username>.github.io/castro-house/`

## Common Edits
- **Change photo count**: Edit `const PHOTO_COUNT = XX;` near top of `<script>`
- **Add/edit history text**: Edit the `<section class="history">` block
- **Swap Google Maps link**: Search for `google.com/maps` in the file
- **Change fonts or colors**: CSS custom properties are at the top of `<style>`
