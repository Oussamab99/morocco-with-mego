# Morocco with Mego

Private tours, day trips and riad hospitality in Marrakech, Morocco — official website.

**Live site:** https://oussamab99.github.io/morocco-with-mego/

## About this project

The entire website is a single self-contained file: `index.html`. No frameworks, no build step, no external dependencies — HTML, CSS, JavaScript and all photos are embedded in one file. This makes it extremely easy to host, update, move or hand over to a new owner.

## Features

- Mobile-first responsive design (sticky header, hamburger menu, touch-friendly buttons)
- 4 detailed trip pages (Sahara desert tours, Atlas Mountains, coastline) with full itineraries, prices and what's included
- Booking system: clients fill in a short form and the request opens directly in WhatsApp, pre-filled with the trip, dates and number of guests — no backend, no account needed for the client
- Contact form, floating WhatsApp button and click-to-call
- SEO meta tags and Open Graph tags for social sharing

## Publishing updates

1. Edit or replace `index.html` (e.g. via "Add file > Upload files", or edit directly on GitHub)
2. Commit to the `main` branch
3. GitHub Pages redeploys automatically within 1-2 minutes

## Contact details (CONFIG block)

Near the end of `index.html` there is a `CONFIG` block — the only place that needs editing:

- `whatsappNumber`: **212666778610** — set (Mego's WhatsApp, digits only)
- `phoneDisplay`: **+212 666 778 610** — set
- `email`: currently `megomorocco@gmail.com` — confirm or replace with the real email
- `instagram` / `facebook` / `tiktok` / `mapsUrl`: add links when available

All visible phone texts, call buttons and WhatsApp links update automatically from this block.

## Custom domain

1. Buy the domain (e.g. `moroccowithmego.com`)
2. In this repo: Settings > Pages > Custom domain, enter the domain
3. At the registrar (Spaceship), add four A records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, plus a CNAME record for `www` pointing to `oussamab99.github.io`
4. Back in GitHub, wait for the DNS check, then enable **Enforce HTTPS**
