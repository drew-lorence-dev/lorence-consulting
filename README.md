# Lorence Consulting, LLC — website

A simple, fast, single-page static site for **Ida Lorence / Lorence Consulting, LLC**.
No build step, no framework — just `index.html`, `styles.css`, and `script.js`.

## Run it locally

Open `index.html` directly in a browser, or serve it:

```powershell
# Python (if installed)
python -m http.server 5173
# then visit http://localhost:5173
```

## Things to fill in before going live

Search the project for `placeholder` and the `TODO` comment in `index.html`:

1. **Contact info** — in the Contact section:
   - Email: replace `hello@lorenceconsulting.example` (visible text AND the `mailto:` href).
   - Phone: replace `(000) 000-0000` and the `tel:+10000000000` href.
2. **Optional** — add real text/numbers, a LinkedIn link, and a custom `og:image` for social sharing.

## Logo files

- `logo.png` — the web logo used across the site (transparent, auto-trimmed from the source).
  On dark sections it's flipped to white with a CSS filter, so one file covers both.
- `logo.svg` — the original source artwork (kept for reference; not loaded by the page).

To regenerate `logo.png` from a new source, replace it directly — the site just references `logo.png`.

## Deploy (pick one — all free for a static site)

- **Netlify / Cloudflare Pages / Vercel** — drag-and-drop the folder, or connect the repo.
- **GitHub Pages** — push to a repo and enable Pages on the `main` branch root.

No backend is required for the current contact-by-link setup. If you later want a
contact form, the simplest no-server option is [Formspree](https://formspree.io) or
Netlify Forms — ask and it can be wired in.

## Structure

| File | Purpose |
|------|---------|
| `index.html` | All content & page structure (single-page, anchored sections). |
| `styles.css` | Styling, palette variables, and responsive layout. |
| `script.js`  | Mobile menu toggle + auto-updating footer year. |

## Editing content

Everything is plain HTML — edit the text directly in `index.html`. The color palette
lives in the `:root` block at the top of `styles.css` (`--teal-700`, `--gold-500`, etc.)
if you ever want to adjust the brand colors.
