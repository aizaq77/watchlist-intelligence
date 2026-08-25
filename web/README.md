# Dashboard (optional)

Requires `STORAGE = 'file'` in the Watchlist node. Self-hosted n8n only.

## 1. n8n must be able to write files

In your `docker-compose.yml`, add to the **n8n** service:

```yaml
    environment:
      - NODE_FUNCTION_ALLOW_BUILTIN=fs
    volumes:
      - ./data/watchlist:/data/watchlist
```

And a sibling service to serve the page:

```yaml
  watchlist-web:
    image: nginx:alpine
    container_name: watchlist-web
    restart: unless-stopped
    ports:
      - "8088:80"
    volumes:
      - ./data/watchlist:/usr/share/nginx/html:ro
```

`watchlist-web:` must align with `n8n:` under `services:`, not under the top-level
`volumes:` block. Check with `docker compose config` before starting.

## 2. Files

Copy `index.html`, `manifest.json` and `sw.js` into `./data/watchlist/`, then
`chown -R 1000:1000 ./data/watchlist`.

Edit two constants near the bottom of `index.html`:

```js
const SAVE_URL   = 'http://YOUR-N8N-HOST:5678/webhook/watchlist-save';
const SAVE_TOKEN = 'CHANGE_ME_SHARED_SECRET';
```

## 3. Editable watchlist (optional)

Import `../n8n/watchlist-save-api.json`, set the same `TOKEN` in its **Validate & Write**
node, and **activate the workflow** — production webhooks only listen when active.

Test:

```bash
curl -s -X POST http://localhost:5678/webhook/watchlist-save \
  -H 'Content-Type: application/json' \
  -H 'X-Watchlist-Token: YOUR_TOKEN' \
  -d '{"assets":[{"symbol":"BTC","name":"Bitcoin","type":"crypto","id":"bitcoin","news":"Bitcoin BTC crypto"}]}'
```

## 4. Install as an app

Serve over HTTPS (reverse proxy with a certificate) — service workers do not run over plain
HTTP except on localhost, so installation and offline caching stay disabled without it.

- **Android/Chrome:** an Install button appears in the header.
- **iOS/Safari:** Share → Add to Home Screen. iOS never shows an install prompt.

After changing `index.html`, bump the cache version in `sw.js` (`wl-shell-v1` → `v2`) or
phones keep serving the old page.

## Security

The save token sits in the page source and travels over your LAN. That is a shared secret,
not authentication — anyone who can reach the page can read it. Do not expose this
publicly without putting real auth (basic auth, OAuth proxy) in front of it.
