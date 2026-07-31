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

The browser scripts handle upload, HEIC/HEIF conversion, crop interaction, frame selection, download, sharing, and frontend state:

- `i18n.js`: Client-side localization engine supporting 12 strategic GDG languages (`en`, `es`, `fr`, `pt`, `yo`, `de`, `tr`, `ar`, `hi`, `ja`, `ko`, `sw`), browser autodetection, URL overrides (`?lang=yo`), `localStorage` persistence, DOM binding (`data-i18n`), string parameter interpolation, and dynamic RTL direction switching for Arabic (`ar`).
- `site.js`: Core app controller managing image crop binding, frame styling, Firebase counter listeners, and language change event listeners.
- `social.js`: Social sharing and localized clipboard text helpers.

Generated avatar previews use stable Blob URLs to ensure reliable rendering on mobile WebKit browsers.

## Firebase

Firebase Hosting serves the static app. Firebase Functions provide the Gemini image-edit endpoint and keep API keys away from the browser.

## Runtime Principle

Keep the default avatar flow client-side and lightweight. Use backend processing only when the user explicitly chooses an AI image-editing path.

