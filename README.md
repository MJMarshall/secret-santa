# Secret Santa

A single-page Secret Santa draw that runs entirely in the browser. It's hosted on GitHub Pages.

- Type names (and optional emails) on your phone, add any "can't draw each other" pairs, then tap **Draw names**.
- Each person gets a private link. Their match is scrambled into the part of the link after `#`, which browsers never send to the server.
- No names, emails or matches are stored in this repo or sent anywhere. The list is saved only in your own browser's local storage, and you can delete it from the page.
- The page makes no external requests. A Content-Security-Policy blocks network calls.

The links are scrambled, not encrypted, so send each one only to its owner.

## Cloudflare (marshallwhitehead.uk/secret-santa/)

`wrangler.jsonc` deploys the page as an assets-only Worker on the route `marshallwhitehead.uk/secret-santa*`. Requests to any other path on the domain don't reach it. The build step copies `index.html` into `dist/secret-santa/` and adds `_headers` (noindex, no-referrer).

- **Automatic (recommended):** In the Cloudflare dashboard, go to Workers & Pages → Create → Import a repository, and pick this repo. Leave the build command empty and keep the deploy command as `npx wrangler deploy`. Every push to `main` then redeploys.
- **Manual:** `npm install && npx wrangler login && npm run deploy`.

`marshallwhitehead.uk` must be a zone in the same Cloudflare account, with a proxied (orange-cloud) DNS record for the root domain.

## Enabling GitHub Pages

Settings → Pages → Build and deployment → Source: *Deploy from a branch*. Choose the branch and `/ (root)`.
