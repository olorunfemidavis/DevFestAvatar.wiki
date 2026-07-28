# Getting Started

This page is for contributors who want to run or update DevFestAvatar locally.

## Requirements

- Node.js 22 for Firebase Functions
- Firebase CLI for local functions and deployment work
- A static web server such as `http-server` for the frontend
- `GEMINI_API_KEY` only when testing the Gemini image-editing function

## Static App

From the main `DevFestAvatar` repository:

```powershell
http-server ./public -p 8081
```

Open the URL printed by the command.

## Firebase Functions

```powershell
cd functions
npm install
npm run serve
```

The Gemini editing endpoint requires `GEMINI_API_KEY` in the function environment. Do not commit secrets into the repository.

## Common Checks

Before opening a pull request or deploying, check the main avatar flow on:

- A desktop browser at normal zoom
- A narrow mobile viewport
- A real mobile browser when image upload or download behavior changed
- Light and dark color schemes

For JavaScript-only edits, at minimum run syntax checks on changed files:

```powershell
node --check public/js/site.js
node --check functions/gemini.js
```

