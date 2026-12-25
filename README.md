# Inkverse

**A visual translation studio for comics, manga, and webtoons.**

Inkverse is a browser-based workspace designed around image-first translation. Add pages, detect dialogue, review translations, and prepare translated artwork.

## Current prototype

- Dark, three-panel translation-studio interface
- Multi-image project loading and page selection
- Image preview and zoom controls
- Source/target language settings
- Font and translation preferences
- OCR text detection with Tesseract.js
- Editable OCR text and translation review
- Glossary and custom translation instructions
- Browser-side image preview; uploads are not sent to an Inkverse server

## Planned features

- Speech-bubble and text-region detection
- Text removal / inpainting
- Per-region translation and editing
- Automatic typesetting inside speech bubbles
- Batch page processing
- Export of fully translated images and project files

## Run locally

Open `index.html` in a modern browser. An internet connection is needed to load Tesseract.js and use the current MyMemory translation endpoint.

## Publish with GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`.
4. Save and wait for the Pages deployment to finish.

The project is a prototype. OCR and translation are available, while automatic image cleanup and translated-image typesetting are not yet implemented.

## Privacy

Images are previewed and processed in the browser for OCR. The translation text is sent to the selected translation provider (currently MyMemory). No image upload server is included in this prototype.
