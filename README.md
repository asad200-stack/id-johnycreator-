# AI Passport & ID Photo

Browser-based passport photo generator with **local** background removal and A4 print sheet. No API keys, no credits, works offline after setup.

## Architecture

```
Frontend (HTML/JS)  →  Local Node server  →  rembg (Python)  →  Transparent PNG
```

- **Frontend:** Camera/upload, face validation, canvas processing, quantity, print sheet (JPG/PDF).
- **Backend:** Minimal Express server that accepts an image and runs `rembg` locally.
- **Background removal:** Unlimited, free, offline (rembg AI model runs on your machine).

## Setup

### 1. Python + rembg

```bash
pip install rembg
```

Optional (faster on GPU): `pip install rembg[gpu]`

### 2. Node server

```bash
cd server
npm install
npm start
```

Server runs at `http://localhost:3000`. Endpoint: `POST /remove-bg` (multipart/form-data, field `image`).

### 3. Frontend

Open `index.html` in a browser (or use any static server, e.g. `npx serve .` from project root). The app sends background-removal requests to `http://localhost:3000/remove-bg`.

## Usage

1. Start the server: `cd server && npm start`
2. Open the app (e.g. double-click `index.html` or `npx serve .`).
3. Take a photo or upload an image.
4. Click **Apply Background** (uses local rembg).
5. Choose background color (white/gray), set quantity, download print sheet (JPG/PDF).

## Project layout

- `index.html`, `app.js`, `styles.css` — frontend
- `server/` — Node + Express + multer; calls `rembg`; `POST /remove-bg`
- `functions/` — Firebase (optional, unrelated to background removal)

No external background-removal APIs, no proxy, no API keys. All processing is local.

---

## Make it work from GitHub Pages (after upload)

To use the app from your GitHub Pages URL (or from any device), you need to **deploy the server** once, then point the frontend to it.

### 1. Deploy the server (Railway or Render)

- **Railway:** Go to [railway.app](https://railway.app), sign in with GitHub, **New Project** → **Deploy from GitHub repo**. Select your repo, set **Root Directory** to `server`, and **Dockerfile** as build (Railway will detect the Dockerfile in `server/`). Deploy and copy the public URL (e.g. `https://your-app.railway.app`).
- **Render:** Go to [render.com](https://render.com), **New** → **Web Service**, connect the repo, set **Root Directory** to `server`, and use **Docker** as environment. Deploy and copy the service URL.

### 2. Set the URL in the frontend

Edit **`config.js`** in the project root and set your deployed URL:

```js
window.REMOVE_BG_SERVER = "https://your-app.railway.app";   // or your Render URL
```

Commit and push. GitHub Pages will serve the updated `config.js`, and the app will call your deployed server instead of localhost. Then the site works from GitHub Pages and from any device.

(If `config.js` is empty or missing, the app uses `http://localhost:3000` — for local use only.)

---

## If someone sends you this project

You can run it on your PC:

1. **Install Python** (if not already), then: `pip install rembg`
2. **Install Node.js** (if not already)
3. Open a terminal in the project folder:
   - `cd server`
   - `npm install`
   - `npm start`
4. Open `index.html` in your browser (from the same PC), or run `npx serve .` in the project root and open the URL shown.

Background removal works only when the app and server run on the **same computer**. No account or API key needed.
