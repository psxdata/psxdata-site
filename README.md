# psxdata-site

The landing page at [psxdata.org](https://psxdata.org): plain HTML and CSS in `public/`, served as Cloudflare Workers static assets. No build step.

## Preview locally

```
python -m http.server 8790 --directory public
```

Or with Wrangler, which matches production:

```
npx wrangler dev
```

## Deploy

Cloudflare Workers Builds deploys `main` on every push. Settings in the Worker's Builds tab:

- Build command: none
- Deploy command: `npx wrangler deploy`

`wrangler.jsonc` attaches the custom domain `psxdata.org`; Cloudflare creates its DNS record and certificate on the first deploy.

## Market snapshot

The KSE-100 and KMI-30 charts, movers, dividend table, REST example and headline numbers come from `public/data/snapshot.json`. `scripts/snapshot.py` builds it with the psxdata library, and `.github/workflows/snapshot.yml` reruns it every weekday after the PSX close and commits the result, which redeploys the site. To refresh it by hand:

```
pip install psxdata
python scripts/snapshot.py
```

The page keeps working if the file is missing; it shows "unavailable" and the fallback numbers in the HTML.

## Security headers

`public/_headers` sets HSTS, nosniff, frame, referrer, permissions and Content-Security-Policy headers on every response (Cloudflare reads it; it is not served as a page). The CSP allows scripts from this origin plus one hash for the inline theme script in `index.html`, styles and fonts from this origin only, and fetches to this origin and `https://api.github.com`. No inline `style` attributes or other inline scripts are allowed, so set styles from JavaScript (`el.style.x = ...`) rather than in markup.

If you edit the inline `<script>` in `index.html`, regenerate its hash and replace the `sha256-...` value in `public/_headers`:

```
python -c "import re,hashlib,base64; h=open('public/index.html',encoding='utf-8',newline='').read().replace('\r\n','\n'); s=re.search(r'<script(?![^>]*src)[^>]*>(.*?)</script>',h,re.S).group(1); print('sha256-'+base64.b64encode(hashlib.sha256(s.encode()).digest()).decode())"
```

The hash covers the exact bytes between the tags, so keep the file's line endings as LF in git.

If the CSP needs a new origin (another API, analytics), add it to `connect-src` or the matching directive in `_headers`.

## Design

Colors, spacing and fonts (Geist, OFL licensed, in `public/fonts/`) match the waitlist and the MCP sign-in pages so every psxdata page looks like one product.
