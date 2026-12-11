# Estimator2

A minimal, phone-first web app to estimate plant disease severity from a leaf image,
part of the TraineR2 family.

1. **Leaf:** tap the background (a plain, single-color background works best) and slide
   the threshold until only the leaf is left uncovered.
2. **Lesions:** tap a lesion and slide the threshold until the pink covers the lesions.
   Tap other lesion colors to add them. Use **Outline lesions** to check the edges.

Severity = lesion pixels ÷ leaf pixels.

Everything runs in the browser: images are never uploaded anywhere. Colors are compared
in CIELAB with lightness weighted half, and the first tap in each step starts from an
automatic (Otsu) threshold. Large images are scaled to at most 1600 px on the longest side.

Saved measurements stay in the browser and can be copied as CSV
(sample, leaf_px, lesion_px, severity_pct, thresholds, time).

The app is a single file, `index.html`. To publish it with GitHub Pages:
Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
