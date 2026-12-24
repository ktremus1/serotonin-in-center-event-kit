# Serotonin In-Center Event Kit

Franchisees pick their center and an event, and get the full kit: invitations, flyers, social posts, email and text copy, RSVP/QR materials, vendor co-branding and the marketing calendar.

Live site: https://serotonin-in-center-events.netlify.app · Netlify site `serotonin-in-center-events` (ID `72e68d58-a6e2-4ef8-93a4-1c7da25cf493`)

## Status of this repo
Assembled Dec 23, 2026, from the live production deploy (`6af1cbd3142baf03ae336cf9`, Nov 2026). The app has always been deployed straight to Netlify without Git.

- It's a **static site**: no Netlify Functions, no build step and no database. Each user's choices are saved in their own browser (`localStorage`). `site/` is published exactly as-is.
- **Photos:** `event-kit-data.js` lists 82 stock photos for the picker. 20 were live; 47 more were recovered on Dec 23, 2026 from the original Claude Design project ("In-center event App") and deployed (`6b2c7c77`). **14 are still missing** (each over 4 MB): event-checkin-champagne, event-injector-consult, event-selfie-moment, injection-shot, injectable-consult, hydrafacial-closeup, hydrafacial-room, microneedling-room, emsculpt-patient, emsculpt-man-closeup, emsculpt-man-provider, coolsculpting-1, coolsculpting-2, redlight-face. They're in that design project under `uploads/stock/`; add them to `site/uploads/stock/`.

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
