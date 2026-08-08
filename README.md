# OmniDex Legal Site (Privacy Policy + Terms)

Static HTML files in this folder are the **publishable** privacy policy and
terms of service. They are designed to be hosted on a static host (GitHub
Pages recommended) and linked from:

- App Store Connect → App Information → Privacy Policy URL
- App Store Connect → App Review → Demo Account (if needed)
- The App's "Settings → Privacy" screen
- The paywall auto-renew disclosure (App Review guideline 3.1.2)

**Live status:** this repository is published as a GitHub Pages site at
`https://claytonpetrosian.github.io/omnidex-legal/`. The privacy policy,
terms, and privacy-safe shared-catch page are served from this repository.
Keep App Store Connect URLs synchronized with the live pages after any legal
document change.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Privacy policy (v1.0) |
| `terms.html` | Terms of service (v1.0) |
| `share.html` | Privacy-safe public catch snapshot fallback for poster QR codes |
| `CNAME` (optional) | Custom domain, e.g. `legal.omnidex.app` |

## Hosting — GitHub Pages (recommended, free)

1. Keep the repository public so GitHub Pages is available on the free plan.
2. Keep this folder's contents at the repository root.
3. Settings → Pages → Build from `main` / root.
4. Live URL: `https://claytonpetrosian.github.io/omnidex-legal/`
5. **Custom domain (optional):** add a `CNAME` file with `legal.omnidex.app`
   and a DNS CNAME record pointing to `<org>.github.io`.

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
