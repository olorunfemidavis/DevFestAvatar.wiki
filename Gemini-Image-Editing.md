# Gemini Image Editing

Gemini image editing is optional. The standard crop-and-frame avatar flow does not require AI processing.

## Backend Flow

1. The frontend sends the selected image to a Firebase Function.
2. The function validates file type and size.
3. The function builds a DevFest-themed image editing prompt.
4. Gemini returns generated image data.
5. The function returns a browser-ready image response to the frontend.

## Module Layout

The implementation is split under `functions/gemini/`:

- `config.js`: model, endpoint, output format, and supported MIME types
- `validation.js`: upload validation and supported input checks
- `prompt.js`: prompt assembly and visual guidance
- `backgrounds.js`: background prompt loading
- `client.js`: Gemini request and response parsing

`functions/gemini.js` remains the public wrapper used by the Firebase function entrypoint.

## Prompt Direction

The generated image should feel like a polished DevFest attendee portrait, not a generic profile picture. It should retain the subject, add culturally grounded environment cues when appropriate, and keep event-badge details clean.

For badge text, prefer either a clear `DevFest 2026` mark or no readable text at all. Avoid fake names, fake roles, random microtext, and especially stale year text.

