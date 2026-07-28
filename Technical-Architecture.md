# Technical Architecture

DevFestAvatar is mostly a static frontend with a small Firebase backend.

## Frontend

The frontend lives under `public/` and uses plain HTML, CSS, and JavaScript. The standard avatar framing flow runs in the browser, which keeps the common path fast and avoids unnecessary backend calls.

Styles are split by concern so the app does not depend on one large stylesheet:

- `tokens.css`: shared color, spacing, and theme variables
- `base.css`: page-level defaults
- `creator.css`: main creator layout and preview surface
- `controls.css`: buttons, frame controls, inputs, and interaction states
- `footer.css`: footer presentation
- `privacy.css`: privacy page styles
- `responsive.css`: viewport-specific adjustments

## JavaScript

The browser scripts handle upload, HEIC/HEIF conversion, crop interaction, frame selection, download, sharing, and frontend state.

Generated avatar previews should use stable Blob URLs where possible, because mobile WebKit browsers can be less reliable with large data URLs.

## Firebase

Firebase Hosting serves the static app. Firebase Functions provide the Gemini image-edit endpoint and keep API keys away from the browser.

## Runtime Principle

Keep the default avatar flow client-side and lightweight. Use backend processing only when the user explicitly chooses an AI image-editing path.

