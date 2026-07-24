# Ikkie's Tikka6 — Landing Page

A single-page, mobile-first site for Ikkie's Tikka6 (Crystal Mall, Eldorado Park), built from the
brand's poster artwork. No build step, no frameworks — plain HTML/CSS/JS, ready for free hosting.

## File structure

```
ikkies-tikka6-site/
├── index.html                 # Multi-file version (links to assets/css & assets/js)
├── README.md                  # This file
└── assets/
    ├── css/
    │   └── styles.css         # All styles + brand color variables
    ├── js/
    │   └── main.js            # Hamburger menu, smooth scroll, menu tabs, WhatsApp links
    └── img/
        ├── hero-poster.jpg    # Full brand poster (hero background + og:image)
        ├── menu-poster.jpg    # Full menu poster (linked from the Menu section)
        ├── item-1.jpg         # Grilled Chicken Tikka Fillet Bunny — cropped from poster
        ├── item-2.jpg         # Half Beef Bunny — cropped from poster
        └── item-3.jpg         # Russian Bunny Special — cropped from poster
```

A second, self-contained `index.html` (CSS and JS inlined in `<style>`/`<script>` tags, images
still loaded from `assets/img/`) is provided separately for quick copy-paste use — see the
"Single-file version" note below.

## What's real vs. placeholder

Pulled directly from your two poster images:
- Brand name, tagline, badges ("New Flavors", "Eldos' Foodies Knows", "Big Flavour Bigger
  Satisfaction"), the three feature callouts, full menu with prices, address, social handle.
- Item photos are cropped directly from your posters (not stock placeholders).

Confirmed for publishing:
1. Contact phone/WhatsApp: the site has been set to +27 78 977 7456 (display) and the
   machine-readable wa.me number is 27789777456. This is used in:
   - `data-wa-number="27789777456"` on `<body>` in `index.html` (used to build wa.me links)
   - the `tel:` links in the Location and Contact sections (formatted as `tel:+27789777456`)
   - `"telephone"` in the JSON‑LD block (formatted as `"+27789777456"`)
   If you need a different number or multiple numbers published, update those three places in `index.html` (and the single-file copy if you're using it).

**Needs your confirmation before you publish:**
2. **Opening hours** are a placeholder (Mon–Thu 10:00–20:00, Fri–Sat 10:00–21:00, Sun 10:00–19:00)
   — neither poster gave hours. Update the `.hours-list` in the Location section and the JSON‑LD openingHoursSpecification.
3. **Map embed** uses a keyless Google Maps query (`?q=...&output=embed`) for the address — it
   works out of the box, but for a pin-perfect location, swap in your exact Google Maps share
   link or Place ID.
4. **Geo coordinates** were left out of the JSON‑LD (no exact coordinates were given) — add
   `"geo": {"@type":"GeoCoordinates","latitude":"...","longitude":"..."}` once you have them.

## Brand kit

| Token | Value |
|---|---|
| Charcoal (background) | `#0f0f0f` |
| Charcoal surface | `#1a1512` |
| Flame orange (primary) | `#E8591C` |
| Orange, pressed | `#b8420f` |
| Ember gold (accent) | `#F2B705` |
| Cream (body text) | `#F6F4F2` |

| Role | Typeface | Notes |
|---|---|---|
| Display / headings | **Anton** | Bold condensed, matches the poster's block lettering |
| Script / tagline | **Caveat** (600/700) | Handwritten accent, matches "Ikkie's" and the tagline |
| Body | **Nunito** | Rounded, warm, easy to read on dark backgrounds |

Type scale: H1 `clamp(3rem, 9vw, 7rem)` · H2 `clamp(2rem, 5vw, 3.25rem)` · H3 `clamp(1.25rem, 2.4vw, 1.6rem)` · H4 `1.1rem`.

All colors and fonts are CSS variables at the top of `styles.css` (`:root`) — change them once
and the whole site updates.

## Hero copy — 3 variants for A/B testing

The live page currently uses the **medium** version.

- **Short:** "Big flavour. Bigger bunny. Order in minutes."
- **Medium (live):** "Flame-grilled meats, loaded chips, and Durban-style bunny chow — made fresh
  at Crystal Mall, ready when you are."
- **Long:** "From sizzling tikka fillets to slow-cooked curry bunnies, every order at Ikkie's is
  grilled hot, piled high, and wrapped in real Eldos flavour. Walk in, WhatsApp ahead, or grab it
  on your way through Crystal Mall — we've got your next favourite meal waiting."

To swap, edit the `<p class="hero-sub">` line in `index.html`.

## Deployment checklist

1. Contact/WhatsApp number has been set to +27 78 977 7456 in `index.html`. If you'd like a different number or to publish multiple contacts, update:
   - `data-wa-number="27789777456"` on `<body>`
   - `tel:` links in Location & Contact sections
   - `"telephone"` in the JSON‑LD block
2. Confirm real opening hours and update the Location section + JSON‑LD.
3. Test every WhatsApp button — each should open `wa.me` with a pre-filled order message.
4. Test the map embed against the real store entrance.
5. Swap `og:url` / JSON‑LD `url` for your live domain once deployed.
6. Replace the placeholder meta description/title if the brand voice changes.

## Deploy — GitHub Pages

```bash
git init
git add .
git commit -m "Initial Ikkie's Tikka6 landing — set published contact to +27 78 977 7456"
git branch -M main
git remote add origin <YOUR-REPO-URL>
git push -u origin main
```

Then in your repo: **Settings → Pages → Build and deployment → Source: `main` branch / root → Save**.
(Alternatively, deploy from a `gh-pages` branch if you prefer keeping `main` clean.)

**One-line deploy with GitHub CLI**, from inside this project folder:

```bash
gh repo create ikkies-tikka6-site --public --source=. --remote=origin && git push -u origin main
```

Your site will be live at `https://<your-username>.github.io/ikkies-tikka6-site/`.

## Deploy — Netlify

**Drag-and-drop (fastest):**
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag the whole `ikkies-tikka6-site` folder onto the page.
3. Netlify gives you a live `*.netlify.app` URL instantly — no account required to preview,
   sign up to keep it permanently.

**Git deploy (for ongoing updates):**
1. Push this folder to a GitHub/GitLab repo (see commands above).
2. In Netlify: **Add new site → Import an existing project → connect your repo**.
3. Build command: *(leave blank — static site)*. Publish directory: `/` (repo root, since
   `index.html` is at the top level).
4. Deploy.

## Deploy — Vercel

1. Push this folder to a GitHub repo.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other**. Build command: *(none)*. Output directory: `.` (root).
4. Deploy — Vercel gives you a `*.vercel.app` URL immediately.

## Free subdomains & custom domains

- GitHub Pages gives you `<username>.github.io/<repo-name>` for free, permanently.
- Netlify and Vercel both give you a free `*.netlify.app` / `*.vercel.app` subdomain, and let you
  rename it (e.g. `ikkiestikka6.netlify.app`) in project settings.
- All three support connecting a **custom domain** (e.g. `ikkiestikka6.co.za`) for free — you pay
  only for the domain registration itself. Some registrars bundle a free first year; renewals
  revert to the normal annual price, so check before committing.

## Single-file version

A second copy of `index.html` with the CSS and JS inlined (no separate `assets/css` or
`assets/js` files needed) is provided for quick copy-paste into any static host. It still expects
an `assets/img/` folder alongside it with the five images listed above — see the delivered
`ikkies-tikka6-single-file` folder for a ready-to-drop copy.

---

If you'd like, I can:
- produce the README.md as a git commit message and diff you can apply locally, or
- generate a small patch/unified-diff for this change,
- prepare the repo-ready commit message (I've suggested one above).
Which would you like next?