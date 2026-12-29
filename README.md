# ClockiFlow — Automatic Netlify Cloud Sync (v2.1 Hardened)

This package wraps your ClockiFlow Pomodoro app (`public/index.html`) with a hardened **Netlify Function + Netlify Blobs** sync backend (`netlify/functions/sync.mjs`) so your focus hours, calendar logs, projects, goals, and quotes stay merged across Mac and Windows.

## 1. Deploy to Netlify (Choose Either Method)

> **Important:** Do not use Netlify drag-and-drop — drag-and-drop only publishes static HTML and skips Netlify Functions.

### Option A: Deploy via GitHub (Recommended — ~2 minutes)
1. Unzip this folder and push its contents to a **private** GitHub repository.
2. In your Netlify dashboard, open your existing ClockiFlow site (or click **Add new site → Import an existing project**).
3. Link that GitHub repository. Netlify reads `netlify.toml` and `package.json`, installs `@netlify/blobs`, publishes `public/index.html`, and activates `/api/sync`.

### Option B: Deploy via Netlify CLI (No GitHub needed)
```bash
npm install
npx netlify login
npx netlify link     # attach to your existing ClockiFlow site (or `npx netlify init`)
npx netlify deploy --prod

```

## 2. Configure Your Private Sync Key (Required by Default)

For security, `/api/sync` fails closed until you configure an environment variable in **Netlify → Project configuration → Environment variables** (then trigger a redeploy):

* **Recommended (Private Sync Key):** Add `SYNC_KEY` set to any passphrase you choose (Unicode and emojis are supported).
  1. Open ClockiFlow on your Mac, enter that passphrase **once**, and click **Save & Sync**.
  2. Click the **Synced** pill in the top bar → **Copy Setup Link** and open it **once** on your Windows PC (it saves the key and removes it from the URL).
* **Optional keyless override:** If you explicitly prefer zero-login sync on an unlisted URL, set `ALLOW_PUBLIC_SYNC=true` instead of `SYNC_KEY`.

## What Was Patched in v2.1

* **Safe ETag & background tab-switch sync:** `cloudSync.etag` only advances after `body.state` is applied locally, and every `POST` goes through the guarded `inFlight` queue so quick tab switches cannot skip remote sessions via `304 Not Modified`.
* **Additive manual JSON merges:** Manual **Merge backup** (`.json` import) runs with `enforceEpoch: false` and stamps newly added archive items so merging old backups continues to work even after using *Replace with backup* or *Undo Last Import*.
* **Server-authoritative `replaceAt` + integer `replaceEpoch`:** Destructive replaces increment a small integer `replaceEpoch` and stamp `replaceAt` using Netlify's server clock (preventing client clock skew from filtering future logs).
* **Unmasked per-field settings & 1:1 normalization:** `settingsAt` only acts as a fallback when `settingsFieldAt` is empty, client and server apply matching string length caps and tombstone pruning, and `sync.mjs` sorts newest-first before applying `MAX_SESSIONS`.
* **Self-healing on corrupted `localStorage` & multi-tab sync:** Corrupted or wiped `clockiflow_state_v1` invalidates any cached ETag to re-download from Netlify Blobs, queued manual syncs await completion properly, and `CLOUD_META_STORAGE` syncs across open browser tabs.
