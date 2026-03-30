# Duczer East — L3 Managed Services Assessment

## Deployment

This is a single-file web application. No build step required.

### Quick test
Just open `index.html` in any modern browser. It works completely offline
after the first load (React and Babel are loaded from CDN on first visit).

### Host anywhere
Upload `index.html` to any static hosting:
- **S3 + CloudFront** — upload to bucket, enable static website hosting
- **Netlify** — drag and drop the file
- **Vercel** — `vercel deploy`
- **GitHub Pages** — commit to a `gh-pages` branch
- **Internal server** — drop into any web server directory

### Storage
Client responses persist in the browser's `localStorage`. Each browser/device
maintains its own separate data. Clearing browser data will reset responses.

### Admin access
Rapid-click the "DUCZER EAST" logo 4 times → enter passcode `de2026`.
This opens the internal pricing model (rates, FTE fractions, shared ops pool).

### Files
- `index.html` — the complete application (43KB)
- `README.md` — this file

### Browser support
Chrome, Firefox, Safari, Edge — all modern versions.
