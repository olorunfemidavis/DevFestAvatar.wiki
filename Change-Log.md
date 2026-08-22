# Change Log

This wiki page summarizes notable DevFestAvatar milestones and mirrors the main application changelog at a narrative level. The repository `CHANGELOG.md` remains the source of truth for implementation-level release details.

## 2026

### 2026.1.5

- Added interactive Google-colored rotating neon border animations around active sections based on user progress (Step 1: Upload, Step 2: Crop/Color, Step 3: Ready).
- Redesigned mobile button layout into a 2-column grid for social buttons (stretching to 50% width each) with a full-width download button below.
- Resolved a CSS specificity bug that caused the "Your avatar is ready" panel to show up by default on page load.
- Restored the footer back to its original clean, static borders.

### 2026.1.4-api

- Added live Gemini Interactions API healthcheck endpoint (GET /gemini-status) in Firebase Functions to test API key validity and quota availability in real time.
- Integrated dynamic UI auto-hiding: the **Gemini AI Edit** button automatically hides from the UI if Gemini credentials are missing, invalid, or over quota.
- Optimized status checks for zero initial page load impact using sessionStorage caching (5-minute TTL), a 2.5s timeout guard, and non-blocking equestIdleCallback background execution.

### 2026.1.4

- Disabled automatic downloads on frame selection; users now preview the generated avatar and manually click Download when ready.
- Added smooth viewport scrolling to automatically focus on the Ready panel after frame generation, dramatically improving mobile usability.
- Optimized the mobile frame style picker into a compact 2-column grid, spanning Gemini AI Edit as a full-width featured row to reduce vertical scroll height by 50%.
- Redesigned Ready panel action buttons: elevated Download as the primary CTA (Google Blue in dark theme) and styled secondary share buttons to eliminate high-glare white pills.
- Updated Step 2 title to "Pick a color" across all 12 supported GDG languages.
- Added path-scoped `database.rules.json` and deployed security rules for Firebase Realtime Database usage counters.

### 2026.1.3

- Added comprehensive multi-language localization (i18n) supporting 12 strategic GDG languages: English (`en`), Spanish (`es`), French (`fr`), Portuguese (`pt`), Yoruba (`yo`), German (`de`), Turkish (`tr`), Arabic (`ar` with RTL support), Hindi (`hi`), Japanese (`ja`), Korean (`ko`), and Swahili (`sw`).
- Added browser language autodetection, URL language overrides (`?lang=yo`), `localStorage` persistence, and a footer language selector dropdown.
- Localized all UI headings, step cards, style picker badge descriptions, upload buttons, share captions, and community count stat lines across `index.html` and `privacy.html`.
- Refined dark theme styling for step cards and footer language selector to maintain high contrast and visual alignment across light and dark modes.

### Current 2026 Work

- Disabled automatic downloads on frame selection; users now preview the avatar and click Download when ready.
- Added smooth viewport scrolling to automatically focus on the Ready panel after frame generation, improving mobile usability.
- Redesigned the Ready panel action buttons: elevated Download as the primary CTA (Google Blue in dark theme) and styled secondary share buttons to eliminate high-glare white pills.
- Added path-scoped `database.rules.json` to lock down Firebase Realtime Database usage counters.
- Preserved uploaded image aspect ratio and canvas shape in Gemini edits so users can decide the final crop in the app.
- Added dynamic Gemini output sizing based on uploaded image dimensions, capped at `1K` for cost and response-size control.
- Expanded the Gemini background inspiration pool to 82 sanitized, background-only cultural scene descriptions.
- Reset Cropme image state and initial fit scale whenever a new image is loaded, so small and large uploads start centered in the preview.
- Added a 2026 campaign screenshot to the wiki.

### 2026.1.2

- Fixed the deployed Gemini image function by deploying the current Interactions API implementation to production.
- Synced the deployed function environment with a working `GEMINI_API_KEY`.
- Verified the production `/gemini-image` endpoint returns generated JPEG output.
- Updated `firebase-functions` to resolve the Cloud Build peer dependency conflict with `firebase-admin`.

### 2026.1.1

- Replaced older bundled JPG starter avatars with 82 anonymized 500x500 WebP assets.
- Reduced bundled starter-avatar asset weight and added Firebase Hosting cache headers for `/images/assets/**`.
- Split Gemini image generation into focused backend modules for config, validation, background loading, prompt text, API response handling, and image-size selection.
- Updated Gemini image generation request handling to use the current Interactions-style request shape while preserving the frontend response contract.
- Removed unused legacy assets and older sample JPG starter avatars.

### 2026 Redesign

- Reworked the landing experience into a focused DevFest Avatar Creator interface.
- Removed the large header/hero row so the page starts with the actual creator flow.
- Introduced a print-artifact inspired layout using DevFest 2026 brand colors, signage borders, agenda-style steps, and responsive panels.
- Added light and dark theme support using the DevFest palette and existing system color preference.
- Improved mobile and desktop responsiveness, including tighter mobile workflow steps and no horizontal overflow on tested viewport sizes.
- Improved mobile Cropme slider visibility with a clearer rail and larger thumb for touch devices.
- Hid frame choices on initial page load and reveal them only after a user uploads a photo.
- Replaced the old open-source badge image with an inline GitHub icon and text link.
- Added an in-house privacy page.
- Disabled Firebase usage writes on localhost/development hosts by default while preserving testing overrides.
- Prevented bundled sample-image downloads from incrementing created-avatar or frame-usage counters.
- Improved iOS generated-preview reliability by using Blob URLs.
- Improved processing overlay contrast and loading affordance in dark mode.
- Normalized HEIC/HEIF upload detection and conversion, including uppercase file extensions.
- Lazy-loaded the HEIC/HEIF converter only when needed.

## 2025

- Added HEIC/HEIF support.
- Added Gemini image editing through Firebase Hosting and Functions.
- Added more default templates and sample images.
- Introduced culturally inspired generated avatar scenes as part of the visual direction.
- Improved mobile responsiveness, branding, and social sharing content.
- Added promotional archive material to the project documentation.

## 2024

- Updated avatar design for the 2024 season.
- Adjusted responsiveness.

## 2022

- Optimized site loading speed.
- Redesigned the page.
- Added Firebase Realtime Database counters.
- Updated the frame and layout for DevFest 2022.

## 2021

- Updated the project for the 2021 season.
- Added GitHub Actions and security documentation.
- Improved lower-resolution screen behavior.

## 2020

- Published the 2020 version.

## 2019

- Initial Firebase-hosted version.
- Added sharing, privacy information, and large-image download fixes.
- More than 2,000 images were generated within 24 hours of the official GDG announcement.
