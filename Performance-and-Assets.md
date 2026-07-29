# Performance and Assets

Speed matters because the app is often opened from mobile devices, shared links, low-bandwidth networks, and event-day social posts.

## Current Approach

- The normal avatar flow runs locally in the browser.
- Heavy AI work is isolated behind an optional Firebase Function.
- Starter imagery is compressed to WebP at 500x500.
- Decorative graphics should usually be SVG or CSS rather than large raster images.
- Large campaign or brand-guide images should stay out of the first page load.
- Gemini output size is selected dynamically but capped at 1K to avoid unexpectedly large responses.

## Asset Naming

Public bundled starter images use neutral sample filenames. This avoids exposing culture labels through browser network logs and keeps the app from inviting users to rank or decode cultural identity from file names.

Source mappings, generation notes, and prompt records should stay outside the public web directory.

## Image Format Guidance

WebP is the preferred bundled format for generated starter portraits because it gives a strong quality-to-size balance across modern browsers. JPG can still be useful for generated source review or archival workflows, but bundled app assets should be optimized before release.

## AI Output Guidance

The generated AI result is an intermediate image. It does not need to be poster-size because the user will crop and frame it as an avatar. A 1K cap is the current balance between quality, latency, file size, and Gemini output cost.
