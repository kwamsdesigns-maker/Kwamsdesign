# KWAMS — Creative Studio Website

Responsive multi-page static website for KWAMS.

## Pages
- `index.html` — studio homepage, selected work, services, approach and contact.
- `about.html` — studio story, philosophy and founder.
- `services.html` — service descriptions and indicative pricing.
- `work.html` — filterable portfolio.
- `project-kwams-identity.html` — internal KWAMS identity case study.
- `contact.html` — project enquiry form that prepares a WhatsApp message.
- `privacy.html` and `terms.html` — website information.
- `404.html` — custom not-found page.

## Brand
- Slogan: **MOVING FORWARD REGARDLESS.**
- Philosophy: **MINIMAL VISUALS. MEANINGFUL STORIES.**
- Charcoal: `#2D2D2D`; black: `#000000`; white: `#FFFFFF`; neutral greys.
- Official logo assets are referenced from the approved KWAMS image URLs.

## Run locally
Open `index.html` in a browser or serve the folder with a static web server.

## Enquiry flow
The enquiry form validates required fields and opens WhatsApp with the visitor's message prefilled. The visitor must review and send the message. The website does not store form data or submit it to a KWAMS server. Attachments are not supported by this form; visitors can share links in the reference field.

For automatic submissions, storage, email notifications or file uploads, connect a real form endpoint (for example, a configured Tally form or server-side form service) and update the privacy notice before enabling it.

## Before public launch
1. Confirm the overlapping branding price references and maintenance billing period.
2. Add only approved client portfolio work and images.
3. Test the WhatsApp enquiry flow on desktop and mobile.
4. Confirm hosting, custom domain and deployment.
5. Review legal notices and project terms for the operating setup.
6. Add shop, payments and digital downloads only after a real commerce and delivery integration is selected.

## Editing
Page content is in individual HTML files. Shared styling is in `styles.css`; shared navigation and scroll reveals are in `script.js`; portfolio filtering is in `work.js`; the enquiry flow is in `contact.js`.
