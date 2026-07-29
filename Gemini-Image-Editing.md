# Gemini Image Editing

Gemini image editing is optional. The standard crop-and-frame avatar flow does not require AI processing and remains the fastest path through the app.

## Backend Flow

1. The frontend sends the selected image to a Firebase Function.
2. The function validates file type and size.
3. The function detects image dimensions when the format supports lightweight server-side inspection.
4. The function chooses a Gemini output size preset, capped at 1K for cost and response-size control.
5. The function builds a DevFest-themed image editing prompt.
6. Gemini returns generated image data.
7. The function returns a browser-ready image response to the frontend.
8. The user crops and frames the generated image in the app.

## Module Layout

The implementation is split under `functions/gemini/`:

- `config.js`: model, endpoint, output format, size presets, and supported MIME types
- `validation.js`: upload validation and supported input checks
- `prompt.js`: prompt assembly and visual guidance
- `backgrounds.js`: random background prompt loading
- `image-size.js`: lightweight JPEG, PNG, and WebP dimension detection and output preset selection
- `client.js`: Gemini request and response parsing

`functions/gemini.js` remains the public wrapper used by the Firebase function entrypoint.

## Prompt Direction

The generated image should feel like a polished DevFest attendee portrait, not a generic profile picture. It should retain the subject, preserve identity and pose, add culturally grounded environment cues when appropriate, and keep the face clear.

The prompt asks Gemini to preserve the uploaded image's original aspect ratio, orientation, canvas shape, and overall framing. It should not crop, zoom, pad, stretch, rotate, square, or recompose the source image. The user should decide the final crop inside the app.

## Cultural Background Guidance

Cultural background prompts are used as environmental inspiration only. They should not change the user's identity, assign ethnicity, or turn the portrait into a costume scene. Backgrounds should remain respectful, contemporary, and secondary to the person.

See [Cultural Visual Inspiration](Cultural-Visual-Inspiration) for the broader design rationale.

## Background Selection

Background inspiration is chosen randomly for each Gemini request. This gives generated images variety while keeping the person as the main subject. Background cues should be secondary, not a busy wallpaper behind the face.

## Output Size Policy

Gemini supports several image output presets, but larger outputs cost more and produce heavier responses. The function picks the nearest suitable preset from the input dimensions and caps automatic output at `1K`.

This gives better quality than always forcing `512`, while avoiding automatic `2K` or `4K` responses for large phone photos.

## Badge and Text Guidance

For badge text, prefer either a clean DevFest event mark or no readable text at all. Avoid fake names, fake roles, random microtext, and especially stale year text.

The generated image should not create Google logos, DevFest wordmarks, arbitrary year text, or other brand marks that the user did not provide.

