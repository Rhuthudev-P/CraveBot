# CraveBot — Public site + Cloudflare Worker API

This folder contains a public frontend (`public/index.html`) and a Cloudflare Worker (`worker/index.js`) that proxies requests to an AI API like unli.AI. The frontend calls `/api/generate` on the same origin.

Quick publish steps (Cloudflare Pages + Worker)

1) Install Wrangler and login:

```powershell
npm install -g wrangler
wrangler login
```

2) Publish the static frontend to Pages:

```powershell
cd f:\projects\CraveBot
wrangler pages publish public --project-name cravebot-pages
```

This will deploy `public/index.html` as your static site.

3) Deploy the Worker and bind it to a route for your site:

```powershell
# Publish the Worker
wrangler publish --name cravebot-proxy
```

Then in the Cloudflare dashboard, create a route that points to the Worker, for example:
- `https://api.yourdomain.com/*`

If you want the frontend to call the Worker via a relative URL like `/api/generate`, configure the Worker route as a subpath of your Pages domain (dashboard → Workers → Routes), or use Pages Functions.

4) Set the API secret for the Worker (do not store keys in source):

```powershell
cd f:\projects\CraveBot
wrangler secret put UNLI_API_KEY
```

5) Update `UNLI_API_URL` if needed in `wrangler.toml` or as a Worker variable.

Security notes
- Never expose `UNLI_API_KEY` to client-side code.
- Use `wrangler secret put` or the Cloudflare dashboard to store secrets.

Customization
- To host both UI and API from a single deployment, you can use the `site` feature or modify the Worker to serve static assets and handle `/api/*` requests.
