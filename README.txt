SL FREE TONE — PWA WEB APP PACKAGE
====================================

Package Files:
1. index.html       - Main Octapad PWA interface (Web Serial + WebUSB OTG, Add/Delete Pads, Presets)
2. manifest.json    - PWA configuration (Standalone Landscape App mode)
3. sw.js            - Service Worker for Offline caching
4. icons/           - App icons (icon-192.svg, icon-512.svg)

How to Deploy / Run:
- Upload all files in this folder to any HTTPS static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel) or run via a local HTTP server (e.g. VS Code Live Server / `python -m http.server 8080`).
- Open in Google Chrome or Microsoft Edge.
- Click "Install App" (or browser address bar Install icon) to install as a standalone app with offline support.
