# Kitaabi support site

The public support page, privacy policy and terms for **Kitaabi** ("Kitaabi: Arabic Learning" on the App Store), the Modern Standard Arabic app. GitHub Pages serves it from `main` at https://aslater100.github.io/kitaabi/. Those addresses are the support and privacy URLs in App Store Connect, so don't rename this repo or move the files.

| File | Page |
|---|---|
| `index.html` | Landing and support page (features, support, common questions) |
| `home.css`, `img/` | The landing page's styles, icon and screenshots |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of use |
| `style.css` | Styles for the privacy and terms pages |
| `es/privacy.html` | Redirect only. The Spanish privacy policy moved to https://es.kitaabi.co/privacy.html. Keep this file so the old link still works. |

## What belongs here

Only public pages for the Arabic app. These files are the live copy. The landing page (`index.html`, `home.css`, `img/`) is built in `site/` in the private app repo `aslater100/kitaabi-app` and copied here; the 1.0 version went up on 2026-12-05. `privacy.html` and `terms.html` are edited here. The Spanish app, Kitaabi Español, has its own site in [`aslater100/kitaabi-espanol-support`](https://github.com/aslater100/kitaabi-espanol-support).

## What doesn't belong here

- **kitaabi.co.** That domain serves the web app, deployed by hand from `web/` in `kitaabi-app`. This repo must never be connected to Vercel: on 2026-11-22 a push here replaced kitaabi.co with this site.
- App code, docs or anything private.

## Updating

Edit the file here, push to `main`, then reload the page after about a minute.
