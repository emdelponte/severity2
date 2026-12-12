# SeverityAI

A minimal, phone-first web app to estimate plant disease severity from a leaf image,
part of the TraineR2 family.

1. **Leaf**, in one of two ways:
   - **By color:** tap the background (a plain, single-color background works best) and
     slide the threshold until only the leaf is left uncovered.
   - **AI (tap the leaf):** for complex backgrounds. Tap the leaf and a Segment Anything
     model (SlimSAM, `Xenova/slimsam-77-uniform`, through Transformers.js 3.8.1) outlines
     it. Tap again to add missing parts, or switch to "Tap removes" to exclude areas.
     The model (tens of MB) downloads from Hugging Face on first use and runs in the
     browser (WebGPU when available, otherwise WebAssembly); the image stays on the device.
     Holes inside the leaf mask are filled, so lesions always count as leaf.
2. **Lesions:** tap a lesion and slide the threshold until the pink covers the lesions.
   Tap other lesion colors to add them. Use **Outline lesions** to check the edges.

Severity = lesion pixels ÷ leaf pixels.

The app opens with a splash screen; while it is shown, the AI model starts downloading in
the background, so it is usually ready by the time AI selection is used.

Everything runs in the browser: images are never uploaded anywhere. Colors are compared
in CIELAB with lightness weighted half, and the first tap in each step starts from an
automatic (Otsu) threshold. Large images are scaled to at most 1200 px on the longest side.

Saved measurements stay in the browser and can be copied as CSV
(sample, leaf_px, lesion_px, severity_pct, leaf_method, thresholds, time).

The app is a single file, `index.html`. To publish it with GitHub Pages:
Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
