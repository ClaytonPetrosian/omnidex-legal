# OmniDex Legal Site (Privacy Policy + Terms)

Static HTML files in this folder are the **publishable** privacy policy and
terms of service. They are designed to be hosted on a static host (GitHub
Pages recommended) and linked from:

- App Store Connect → App Information → Privacy Policy URL
- App Store Connect → App Review → Demo Account (if needed)
- The App's "Settings → Privacy" screen
- The paywall auto-renew disclosure (App Review guideline 3.1.2)

**Live status (2026-08-08):** this folder is deployed to the public GitHub Pages
site `https://claytonpetrosian.github.io/omnidex-legal/`. The privacy policy,
terms, and `share.html` snapshot page are reachable; keep ASC metadata synced
with these URLs after future legal changes. The root-domain AASA file is
published separately at `https://claytonpetrosian.github.io/.well-known/apple-app-site-association`
from the public homepage repository (commit `295a3e4`, HTTP `200` verified).

## Files

| File | Purpose |
|------|---------|
| `index.html` | Privacy policy (v1.0) |
| `terms.html` | Terms of service (v1.0) |
| `share.html` | Privacy-safe public catch snapshot fallback for poster QR codes |
| `marketing.html` | Public product/marketing page with App Store CTA |
| `support.html` | Support and FAQ page for App Store Connect and users |
| `species/index.html` | Indexable hub for the shipped fishing catalog |
| `species/*.html` | Generated species pages with ID keys, habitat, comparison cues, and conservation reminders |
| `species.css` | Shared stylesheet for the generated species guide |
| `sitemap.xml` | Root sitemap for the species hub and generated pages (the hub also keeps `species/sitemap.xml`) |
| `apple-app-site-association` | Source copy of the root-domain Universal Link association file |
| `CNAME` (optional) | Custom domain, e.g. `legal.omnidex.app` |

## Hosting — GitHub Pages (recommended, free)

1. Keep the public `omnidex-legal` repository and its root files in sync.
2. Settings → Pages → Build from `main` / root.
3. Live URL: `https://claytonpetrosian.github.io/omnidex-legal/`
5. **Custom domain (optional):** add a `CNAME` file with `legal.omnidex.app`
   and a DNS CNAME record pointing to `<org>.github.io`.

### Universal Links

The legal Pages project is a sub-path, so it cannot serve the root
`/.well-known/apple-app-site-association` endpoint required by iOS. The app
therefore associates `applinks:claytonpetrosian.github.io`, while the matching
root AASA file is maintained in the public `ClaytonPetrosian/claytonpetrosian.github.io`
repository. A new signed build containing that entitlement and a clean-device
tap-through are still required before marking Universal Links complete.

### Species guide publishing

Run `npm run generate:species-pages` from the OmniDex repository after changing
`src/data.ts`, then run `npm run verify:species-pages`. Copy the generated
`docs/privacy-site/species/`, `docs/privacy-site/species.css`, and
`docs/privacy-site/sitemap.xml` and `docs/privacy-site/species/` into the public
`omnidex-legal` Pages repository.
The generated pages are catalog notes only: they do not contain user captures,
locations, raw coordinates, or claims of regulatory advice.

## URL forms to paste into App Store Connect

```
Privacy Policy URL:  https://claytonpetrosian.github.io/omnidex-legal/
Terms of Use URL:    https://claytonpetrosian.github.io/omnidex-legal/terms.html
```

## Before publishing — checklist

- [ ] Replace `privacy@omnidex.app` and `legal@omnidex.app` with monitored inboxes.
- [ ] Fill in the **Entity** line (OmniDex, LLC / individual / etc.) once the
      legal entity is registered.
- [ ] Fill in the **Governing Law** jurisdiction in `terms.html`.
- [ ] Have counsel review the documents (especially §3 informational-only
      disclaimer, §4 subscription auto-renew language, §8 limitation of
      liability) before public launch.
- [ ] Bump the version number and update "Effective" date on every change.

## Updating

1. Edit the relevant `.html` file.
2. Bump the version number (`v1.0` → `v1.1`).
3. Update the "Effective" date.
4. Commit and push. GitHub Pages deploys automatically.
5. Mirror the change inside the App (e.g. paywall disclaimer copy).
