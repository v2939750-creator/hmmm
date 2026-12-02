# ZEVRN — Wear Your Identity

ZEVRN is a React storefront served by an Express API, with SQLite-backed commerce features.

## Requirements

- Node.js 22.x
- npm 10+

## Run locally

```bash
npm ci
cp .env.example .env
# Set ADMIN_PASSCODE and SESSION_SECRET in .env before using the admin panel.
npm run dev
```

Open http://localhost:3000.

## Production build

```bash
npm ci
npm run build
npm start
```

The Express server serves the Vite build from `dist/` and exposes the API under `/api`.

## Deploy to Render

1. Push this repository to GitHub.
2. In Render, choose **New → Blueprint** and connect the repository. Render reads `render.yaml`.
3. Set the required secret values in the Render service environment:
   - `ADMIN_PASSCODE`: choose a strong, unique admin passcode.
   - `SESSION_SECRET`: use a random secret of at least 32 characters.
   - `APP_URL`: your public Render service URL (for example `https://your-service.onrender.com`).
4. Add payment/shipping credentials only when enabling those integrations. Keep all secrets in Render, never GitHub.
5. Deploy and check `https://YOUR-SERVICE.onrender.com/api/health`.

### Important: persistent commerce data

The included `data/zevrn.db` is a sanitized starter database containing the product catalogue and storefront settings only. Customer accounts, addresses, orders, payment records, shipment records, and the previous admin passcode hash have been removed.

The default Render free service has an ephemeral filesystem. SQLite changes and uploaded product images can be lost when the service restarts or redeploys. For a live store, attach a persistent disk on a paid Render plan, mount it at `/var/data`, and set `DATA_DIR=/var/data` (the disk configuration is documented in `render.yaml`), or configure a durable external database/storage solution before accepting real orders.

## Environment variables

See `.env.example` for the supported configuration. Never commit `.env` or real API keys.

## GitHub upload

Commit the source, `package-lock.json`, and sanitized starter database. Do not commit `.env`, runtime uploads, SQLite WAL/SHM files, customer/order exports, or real credentials.
