# kidily.org

The public website for Kidily: home page, privacy policy, terms, data-deletion page, email logo, and the universal-link files the app relies on.

- `web/` is the site. Everything in it is published as is.
- `.github/workflows/website.yml` publishes `web/` to GitHub Pages on every push to `main`.
- `web/.well-known/apple-app-site-association` opens email links in the iPhone app. Keep it in place.

This repo is public. Don't commit app code, keys or internal notes here.
