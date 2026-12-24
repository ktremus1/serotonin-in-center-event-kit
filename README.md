# Serotonin In-Center Event Kit

Franchisees pick their center and an event, and get the full kit: invitations, flyers, social posts, email and text copy, RSVP/QR materials, vendor co-branding and the marketing calendar.

Live site: https://serotonin-in-center-events.netlify.app · Netlify site `serotonin-in-center-events` (ID `72e68d58-a6e2-4ef8-93a4-1c7da25cf493`)

## Status of this repo
Assembled Dec 23, 2026, from the live production deploy (`6af1cbd3142baf03ae336cf9`, Nov 2026). The app has always been deployed straight to Netlify without Git.

- It's a **static site**: no Netlify Functions, no build step and no database. Each user's choices are saved in their own browser (`localStorage`). `site/` is published exactly as-is.
- **Missing photos:** `event-kit-data.js` lists 82 stock photos in `STOCK` (the photo picker), but only 20 exist on the live site, and all 20 events' default photos are among them. The other 62 picker thumbnails 404 in production. They were most likely dropped when the site was redeployed in Nov 2026. If someone finds the originals, add them to `site/uploads/stock/<name>.png`.

## Files
| Path | What it is |
|---|---|
| `site/index.html` | The whole app: markup, styles and logic |
| `site/event-kit-data.js` | Content: centers (phones, addresses, socials), the 20 events, stock photo list, calendar, listings, compliance copy |
| `site/support.js` | Runtime helper from the Claude Design export |
| `site/uploads/` | Logos, `stock/` event photos, `vendors/` partner logos |

## Run locally
```bash
cd site && python3 -m http.server 8080   # open http://localhost:8080
```

## Deploy
`npx netlify deploy --dir site --prod --site 72e68d58-a6e2-4ef8-93a4-1c7da25cf493`. Or link this repo in Netlify (Site configuration → Build & deploy → Link repository) with publish directory `site` and no build command.
