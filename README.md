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
