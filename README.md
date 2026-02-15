# Expiration Risk – Prototype App (Vite + React)

## Run locally
1. Install Node.js (LTS).
2. In this folder:
   - `npm install`
   - `npm run dev`
3. Open the local URL Vite prints (usually http://localhost:5173).

## Build for deployment (Netlify)
- `npm run build`
- Deploy the `dist/` folder

Netlify settings:
- Build command: `npm run build`
- Publish directory: `dist`

## Notes
- Dashboard → Expiration Risk list → Item detail (click-prototype).
- Demo date is fixed to 2026-02-15 for consistent “days left” values.
