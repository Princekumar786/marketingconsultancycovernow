# CoverNow website

A plain HTML/CSS/JS site. There is no build step: upload the folder as it is.

## Pages

| File | Page |
|---|---|
| `index.html` | Home |
| `services.html` | Services |
| `approach.html` | How an engagement runs |
| `packages.html` | Packages and billing questions |
| `about.html` | About |
| `contact.html` | Contact form, phone, WhatsApp, email |
| `refund-policy.html` | Refund policy (linked in every footer) |
| `cancellation-policy.html` | Cancellation policy (linked in every footer) |
| `404.html` | Shown by Cloudflare for any missing page |

Shared files live in `assets/` (`css/styles.css`, `js/main.js`, `favicon.svg`).

All links use clean URLs (`/services`, not `services.html`). Cloudflare serves them automatically and redirects any old `.html` address to the clean one.

## Preview locally

```
python serve.py
```

Then open http://127.0.0.1:8080. The script behaves like Cloudflare: clean URLs work, `.html` addresses redirect, and missing pages show `404.html`. Opening the HTML files directly by double-clicking will not load styles, because links are root-relative.

## Deploy

The live site is a Cloudflare Worker (`marketingconsultancycovernow`) connected to this GitHub repo. Every push to `main` deploys automatically, usually within a few minutes.

- `wrangler.jsonc` tells Cloudflare to publish this folder and to show `404.html` for missing pages. Keep its `name` the same as the Worker name in Cloudflare, or the deploy will fail.
- `.assetsignore` lists repo files that should not be public (README, `serve.py`, config files).
- `_headers` adds basic security headers.

## Caching

Files in `/assets/` are cached by browsers for 7 days (see `_headers`). After you change `styles.css` or `main.js`, bump the `?v=` number on their links in every HTML page, or visitors will keep seeing the old version for up to a week.

## Things to edit

- **Domain**: `covernow.co.in` is used in canonical links, `robots.txt` and `sitemap.xml`. Change it there if the site lives elsewhere.
- **Phone, WhatsApp, email**: they appear in every page and in `assets/js/main.js` (top of the file).
- **Contact form**: nothing is stored on a server. The form opens the visitor's email app or WhatsApp with their message filled in. To receive form submissions directly, connect a form service (e.g. Formspree) or a Cloudflare Pages Function later.
- **Refund and cancellation policies**: notice periods (30 days) are in `cancellation-policy.html`. The 14-day fix window and refund timelines (reply in 2 working days, refund in 7) are in `refund-policy.html`. Check they match your contracts, and change the "Last updated" date when you edit either page.
- **Icons**: Streamline Core Line (free, CC BY 4.0). The credit in the footer is required by that licence. Remove it only if you replace the icons.
