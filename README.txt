ReceiptFlow Pro — Standalone Edition

Files
- index.html: complete single-file app.

Run locally
1. Open index.html in a modern browser (Chrome or Edge recommended).
2. Your records are stored in this browser's localStorage on this device.
3. Use Settings & Privacy to export a JSON backup before clearing browser data.

Supported imports
- CSV / TSV / TXT / JSON: built-in parsing.
- XLSX / XLS: SheetJS is loaded from a CDN when needed.
- Text-based PDF: PDF.js is loaded from a CDN when needed.
- JPG / PNG / WEBP: Tesseract.js OCR is loaded from a CDN when needed.
The first use of Excel/PDF/image processing requires an internet connection to fetch the library.
Scanned PDFs are not OCR-processed by this release; use image OCR on page images or export searchable text first.

Deploy to GitHub Pages
1. Extract this ZIP.
2. Upload index.html to the root of your GitHub Pages repository, replacing the previous index.html.
3. Commit the change and wait for GitHub Pages to publish.

Important production boundaries
- This is a local-first standalone browser application, not a hosted SaaS backend.
- There is no user authentication, cloud sync, server database, or secure subscription entitlement.
- The analyst uses transparent local rules and aggregation; it is not a generative AI model.
- Paddle payments are intentionally not activated in this static file. A secure server and verified webhooks are required before accepting subscriptions.
- Do not use this standalone edition as a substitute for professional accounting review.
