# ConsentVault – self-hosted iPad app

A static web app (no server code, no build step). Client records are stored in a
database inside the iPad's browser (IndexedDB). Only these app files are hosted;
no client data is ever sent to the host.

## Files
- `index.html` – the whole app
- `manifest.webmanifest` – name, icons and "standalone" display settings
- `sw.js` – service worker that caches the app so it opens offline
- `icons/` – app icons

## Option A: GitHub Pages (free)
1. Create a GitHub account and a new repository (e.g. `consentvault`). Private repos
   need a paid plan for Pages; a public repo is fine because it holds no client data.
2. Upload every file and the `icons` folder (keep the structure) to the repo root.
3. Repo **Settings → Pages → Build and deployment**: Source = "Deploy from a branch",
   Branch = `main`, folder = `/ (root)`. Save.
4. After about a minute your address appears: `https://<username>.github.io/consentvault/`

## Option B: Netlify Drop (quickest, free)
1. Go to https://app.netlify.com/drop and drag the unzipped folder onto the page.
2. You get an `https://….netlify.app` address immediately.

## Any other host
Upload the files to any HTTPS web host, keeping the same folder structure.
HTTPS is required for offline mode and the install features.

## Install on the iPad
1. In **Safari**, open your address.
2. Tap **Share → Add to Home Screen → Add**.
3. Open ConsentVault from the Home Screen icon. Do all real data entry here.
4. Go to **Settings**: enter organisation and practitioner names, set a PIN.
5. Turn on airplane mode and reopen the app once to confirm it works offline.

## Important
- Records live per browser per device. The Home Screen icon and Safari tabs keep
  separate databases. Choose one (the icon) and use only that.
- Deleting the Home Screen icon, or clearing Safari website data, deletes the records.
  Use **Settings → Backup & restore** regularly and store backups securely.
- Updating the app: change the files, then change `CACHE = "consentvault-v1"` in `sw.js`
  to `v2`, `v3`… so devices fetch the new version. Open the app online twice to apply it.
- The PIN is a screen lock, not encryption. Keep an iPad passcode enabled.
- Templates are generic. Have your own legal advisor review the wording.
