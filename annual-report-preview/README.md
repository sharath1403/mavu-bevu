# Annual Report Flipbook Preview

Static HTML/CSS/JavaScript flipbook for the Young Indians, Mysuru Annual Report 2026.

## Route
`/annual-report-preview/`

## Runtime
- PDF.js renders pages from `assets/annual-report-2026.pdf`.
- StPageFlip provides page-turn animation.
- PDF.js and StPageFlip are loaded from jsDelivr CDN.
- The viewer renders a small page window around the current page to reduce memory pressure on phones.

## Important
The PDF is a separate large asset and must be placed at `annual-report-preview/assets/annual-report-2026.pdf` before the reader can load. Do not publish the route as a working report until the exact approved PDF is present. This preview is marked noindex, but noindex is not access control. Confirm publication permission before making the report public.
