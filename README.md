# Lyncrest International College Website

Production-grade multinational website for Lyncrest International College.

## Included
- Premium responsive frontend with multi-page admissions portal
- Real media integration (gallery/video embeds)
- Node.js API backend with SQLite storage
- Inquiry form integration to API
- Optional SMTP email delivery via Nodemailer
- CMS admin page for no-code homepage content updates
- SEO setup (schema.org, sitemap, robots, canonical, Open Graph)
- Performance setup (service worker + web manifest)

## Project Structure
- `index.html` main homepage
- `pages/` admissions portal + contact + admin CMS page
- `assets/css/main.css` global styles
- `assets/js/main.js` site interactions + API integrations
- `assets/js/admin.js` CMS interface logic
- `server/server.js` API server
- `server/db.js` SQLite initialization and data access

## Setup
1. Copy environment file:
   - Windows PowerShell: `Copy-Item .env.example .env`
2. Update `.env` values:
   - `CMS_TOKEN`
   - `ANALYTICS_ID` (optional)
   - SMTP values for email notifications (optional)
3. Install dependencies:
   - `npm install`
4. Run locally:
   - `npm run dev`
5. Open:
   - `http://localhost:3000`

## CMS Access
- URL: `/pages/admin.html`
- Use `CMS_TOKEN` from `.env`.
- Editable fields:
  - Hero title and subtitle
  - Director message and identity
- Inquiry records are visible in the CMS panel.

## Notes
- Replace `downloads/lyncrest-prospectus.pdf` with your final branded document.
- Replace placeholder social links in JSON-LD when official profiles are available.
