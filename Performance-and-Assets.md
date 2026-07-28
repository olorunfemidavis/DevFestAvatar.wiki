# Performance and Assets

Speed matters because the app is often opened from mobile devices, shared links, and event-day social posts.

## Current Approach

- The normal avatar flow runs locally in the browser.
- Heavy AI work is isolated behind an optional Firebase Function.
- Starter imagery is compressed to WebP at 500x500.
- Decorative graphics should usually be SVG or CSS rather than large raster images.
- Large campaign or brand-guide images should stay out of the first page load.

## Asset Naming

Public bundled starter images use neutral sample filenames. This avoids exposing culture labels through browser network logs and keeps the app from inviting users to rank or decode cultural identity from file names.

Source mappings, generation notes, and prompt records should stay outside the public web directory.

## Image Format Guidance

WebP is the preferred bundled format for generated starter portraits because it gives a strong quality-to-size balance across modern browsers. JPG can still be useful for generated source review or archival workflows, but bundled app assets should be optimized before release.

