# Magicar Auto Detailing — Mobile Detailing (Clearwater)

A rebranded clone of the premium car-detailing site template. The design and
structure are unchanged; only the branding, content, colors and a few visual
details differ. All business content lives in the `CONFIG` object at the top of
`script.js`; colors are CSS custom properties in the `:root` themes in `styles.css`.

## What was set for this site
| Field | Value |
|---|---|
| Business name | Magicar Auto Detailing (short: Magicar) |
| City | Clearwater, FL |
| Service area | Clearwater · Dunedin · Largo · Palm Harbor · Safety Harbor |
| Phone | (727) 444-0448 |
| Email | hello@magicarautodetailing.com |
| Rating / reviews | 4.8★ · 102 reviews |
| Theme (color preset) | gold |
| Heading / body font | Space Grotesk / Inter |
| Button style | pill |
| Hero showcase image | assets/gallery-6.jpg |
| Tagline | Clearwater's premium mobile detailing |
| Hero headline | Showroom shine, delivered across Clearwater. |
| Testimonials | 3 real review snippets (rewritten & trimmed) |
| Service / plan copy | variant 0 (wording differs from sibling sites) |
| Gallery order | rotated by 3 |
| <title> + meta description + theme-color | updated to Magicar Auto Detailing / Clearwater |

## Deploy (no build step)
- **GitHub Pages:** push to GitHub, then **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. Live at `https://<user>.github.io/magicar-auto-detailing/`.
- **Netlify:** drag this folder onto <https://app.netlify.com/drop>, or `netlify deploy --prod --dir=.`.
- **Local:** open `index.html`, or run `python3 -m http.server`.
