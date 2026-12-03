# Terra Digester — Website

Static marketing site for Terra Digester (Brussels-based biotech: anaerobic digestion / organic waste composting).

## Architecture

- **Hosting**: GitHub Pages (external repo `silencedeyak/Terradigester`), branch `main`, custom domain `www.terradigester.com`
- **DNS / CDN**: Cloudflare — proxy only. No Cloudflare Pages, Workers or D1.
- **Domain policy**: apex `terradigester.com` → 301 → `www.terradigester.com` (Cloudflare Single Redirect rule `apex to www`, source `http*://terradigester.com/*`, target `https://www.terradigester.com/${2}`, 301, query string preserved). The apex origin was intermittently returning 521/525; the rule removes that path entirely.
- **SSL**: Cloudflare `Full` (not *strict* — the apex GitHub Pages origin does not present a valid certificate for the apex hostname).
- **Contact form**: Formspree (`https://formspree.io/f/xgaogpkl`), native POST. Redirect to the thank-you page is handled client-side (`fetch()` + `Accept: application/json` → `window.location.href = form.dataset.thanksUrl`), so no paid Formspree customisation is required.

## Pages (40 files)

| Language | Directory | Partner page |
|---|---|---|
| EN | `/` | `partners.html` |
| FR | `/fr/` | `fr/partenaires.html` |
| DE | `/de/` | `de/partner.html` |

Per language: index, about, food-waste-systems, bio-toilet-solutions, dairy-farmers-system, buy-carbon, technology, contact, privacy-policy, terms-of-use, partner page. Plus thank-you pages: `thank-you.html`, `fr/merci.html`, `de/danke.html`.

Redirect stubs keep the old `/reseller-program.html` URLs alive (canonical + `http-equiv="refresh"` + `window.location.replace`).

## Localisation notes

- Language switcher in the header (desktop + mobile): `/index.html`, `/fr/index.html`, `/de/index.html`
- French: "Programme Partenaires" / "Partenaires"
- German: "Partnerprogramm" / "Partner"
- `canonical` and `hreflang` point at `https://www.terradigester.com/...`

## Deploy

```bash
git add -A && git commit -m "..." && git push origin main
```

GitHub Pages rebuilds automatically. If the CDN serves stale content, purge the cache in the Cloudflare dashboard (Caching → Configuration → Purge by URL).

## Maintenance notes

- GitHub Pages serves a **200 with the homepage** for any missing file instead of a 404 — a broken internal link looks like a redirect to the home page, not an error. After editing links, crawl the repo rather than trusting HTTP status codes.
- Keep relative links inside `/fr/` and `/de/` pointing at the localised filename (`partenaires.html`, `partner.html`), not the root file.
