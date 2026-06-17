# OmniDex Legal Site (Privacy Policy + Terms)

Static HTML files in this folder are the **publishable** privacy policy and
terms of service. They are designed to be hosted on a static host (GitHub
Pages recommended) and linked from:

- App Store Connect → App Information → Privacy Policy URL
- App Store Connect → App Review → Demo Account (if needed)
- The App's "Settings → Privacy" screen
- The paywall auto-renew disclosure (App Review guideline 3.1.2)

## Files

| File | Purpose |
|------|---------|
| `index.html` | Privacy policy (v1.0) |
| `terms.html` | Terms of service (v1.0) |
| `CNAME` (optional) | Custom domain, e.g. `legal.omnidex.app` |

## Hosting — GitHub Pages (recommended, free)

1. **Create a public repo** `omnidex-legal` (or use a `gh-pages` branch of
   this repo if you'd rather keep it under the same GitHub account).
2. Copy this folder's contents to the repo root (or `docs/` for project
   pages).
3. Settings → Pages → Build from `main` / root.
4. Live URL: `https://<org>.github.io/omnidex-legal/`
5. **Custom domain (optional):** add a `CNAME` file with `legal.omnidex.app`
   and a DNS CNAME record pointing to `<org>.github.io`.

## URL forms to paste into App Store Connect

```
Privacy Policy URL:  https://<org>.github.io/omnidex-legal/
Terms of Use URL:    https://<org>.github.io/omnidex-legal/terms.html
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
