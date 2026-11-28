# MUHSIN — Creative Portfolio

A responsive Arabic/English portfolio for photography, video, Lightroom edits and AI artwork.

## Live deployment
The production site runs on Cloudflare Workers. The current Worker source is `cloudflare/worker.js` and uses the existing D1 database and R2 bucket bindings. The admin dashboard is available at `/admin` on the deployed site.

The dashboard includes portfolio/video management and announcement management. Announcements are stored in the existing D1 `site_ads` table; no manual database migration is required.

## Source and deployment notes
- `index.html` is a static preview of the portfolio interface.
- `cloudflare/worker.js` is the current production Worker source, including the protected admin APIs.
- Keep Cloudflare secrets in Worker secret bindings; never commit secret values to GitHub.
- The live production URL is managed by the Cloudflare Worker deployment.

## Personalize before launch
- Replace the sample Unsplash images in `index.html` with your own work.
- Update the email, Instagram and WhatsApp links in the contact section.
- Change the sample project titles and categories to your real portfolio entries.

## Important
The production Worker includes authenticated administration, persistent D1 metadata, R2 media storage, portfolio and video management, and scheduled announcement publishing. Do not publish private original media or secret values in the public frontend.
