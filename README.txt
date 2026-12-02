SG-01 Assembly Simulator, PWA package
1. Upload this whole folder to Vercel / Netlify / GitHub Pages (needs HTTPS).
2. Open the link on a phone: Chrome menu > "Install app" / Safari Share > "Add to Home Screen".
3. After the first load it works offline (service worker caches everything).
Local test:  python3 -m http.server 8000   then open http://localhost:8000
To update: change files, then bump CACHE = 'sg01-sim-v2' in sw.js.
