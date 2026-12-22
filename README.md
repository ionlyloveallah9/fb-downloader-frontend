# FB Downloader: Frontend

Static website (HTML, no build step). It talks to the backend API, which is a separate repo.

## Deploy on Vercel

1. Open `config.js` and set your backend address:
   ```js
   window.FBD_API = 'https://your-backend-address';   // https, no trailing slash
   ```
2. Push this folder to its own GitHub repo.
3. In Vercel: **Add New > Project**, import the repo. Framework Preset: **Other**. Leave build command and output directory empty. Deploy.
4. Copy your Vercel address (for example `https://fb-downloader.vercel.app`) and set it as `ALLOWED_ORIGINS` on the backend. If you add a custom domain later, add it there too (comma separated).

## Run locally

Any static server works, for example `npx serve .` or VS Code Live Server. For local testing set `window.FBD_API = 'http://localhost:3000'` and run the backend with `ALLOWED_ORIGINS` set to the address the page opens on.

## Files

- `index.html`: the whole app
- `config.js`: backend address (the only file you edit)
- `vercel.json`: headers and clean URLs
- `img/`, icons, `manifest.webmanifest`: assets
