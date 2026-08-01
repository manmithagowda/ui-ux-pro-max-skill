# Vaarya Parampara — Homepage Directions

Three self-contained homepage variants for Vaarya Parampara, a curated
Kanjivaram silk archive. Open `index.html` to compare all three, or open a
variant directly:

- `variant-a-editorial-archive.html` — Editorial Museum Archive (given direction A)
- `variant-b-sensory-tactile.html` — Sensory & Tactile (given direction B)
- `variant-c-threshold.html` — Threshold / Temple Dusk (original direction)

## Viewing

Each page is fully self-contained — fonts, Three.js, and GSAP/ScrollTrigger
are vendored under `vendor/` (no CDN, no build step, no network required).
Serve the folder with any static server and open in a browser, e.g.:

```bash
cd vaarya-parampara
python3 -m http.server 8000
# then open http://localhost:8000/
```

Opening the files directly via `file://` also works in most browsers, since
everything is local.

## Notes

- The 3D silk hero on each variant is a custom Three.js/GLSL shader (vertex
  noise for fabric drape + screen-space normals for sheen), not a packaged
  library component — built for this brief after surveying 21st.dev's
  animated hero components for technique/inspiration.
- `vendor/` is vendored via npm (Three.js, GSAP, `@fontsource` font files)
  rather than linked to a CDN, so the pages work offline and render
  identically wherever they're opened.
