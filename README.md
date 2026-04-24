# ccr-repair-site

Static Netlify site for the `ccr.repair` short domain. Redirects QR-tag scans of the form `https://ccr.repair/a/:id` to the CCR Customer Portal at `https://portal.cocomrepairs.com/asset/:id`, and serves a minimal editorial splash page at the bare domain.

This is Phase 1, Deliverable A of the CCR Customer Portal build. See the QR strategy spec and build brief in the `Portal-New` orchestration repo for the full picture.

## What's here

- `_redirects` — Netlify redirect rules (the whole point of this site)
- `netlify.toml` — Netlify deploy config
- `index.html` — splash page
- No build step. Deploy is `netlify deploy --prod`.

## Deploy

```bash
# One-time link to the Netlify site
netlify link

# Preview
netlify deploy

# Production (after human curl-verification of preview)
netlify deploy --prod
```

## Verify after deploy

```bash
curl -I https://ccr.repair/a/test123
# Expect: HTTP/2 301, Location: https://portal.cocomrepairs.com/asset/test123

curl -I https://ccr.repair/
# Expect: HTTP/2 200, serves index.html

curl -I https://ccr.repair/nonexistent-path
# Expect: HTTP/2 301, Location: https://www.cocomrepairs.com/
```

## Contact

Kris Porter · (970) 778-5271 · Colorado Commercial Repairs LLC
