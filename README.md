# Tiruchengode Club Football (TCF) — Website

A static, animated website for the academy. No build step — just open `index.html` in a browser, or deploy the folder as-is to any static host (Netlify, GitHub Pages, Hostinger, etc.).

## Pages
- `index.html` — Home
- `about.html` — About / story / mission / timeline
- `programs.html` — Training categories & age groups
- `opportunities.html` — Leagues & tournaments (incl. TCF Girls Trophy)
- `gallery.html` — Filterable photo gallery with lightbox
- `training.html` — Training philosophy, focus areas, schedule, training photos
- `register.html` — Booking form (submits via WhatsApp)
- `contact.html` — Contact info, enquiry form (submits via email), map

## ⚠️ Placeholders to replace before going live
These were set as placeholders per your request — search and replace them everywhere:

| Placeholder | Where | Replace with |
|---|---|---|
| `+91 00000 00000` / `910000000000` | Every page (topbar, footer, register/contact buttons), and `js/main.js` (`WHATSAPP_NUMBER`) | Your real WhatsApp/phone number |
| `info@tcffootball.com` | Every page footer + `js/main.js` (`CONTACT_EMAIL`) | Your real email address |
| Social links (`#` in Instagram/Facebook/YouTube icons) | Topbar & footer, every page | Your real social media URLs |
| League names beyond "TCF Girls Trophy" (`opportunities.html`) | Opportunities page | Real names/dates of other leagues you run |
| Training fees & exact schedule times (`programs.html`, `training.html`) | Marked "Contact for schedule" | Your real days/timings/fees |
| Training highlight video (`training.html`, `.video-showcase`) | Currently a photo slideshow styled like a video player | Replace with a real `<video>` tag or YouTube `<iframe>` embed when you have footage |

**Fastest way to update the phone number everywhere:** open each `.html` file and replace `910000000000` (WhatsApp/tel links) and `+91 00000 00000` (visible text), then update the two constants at the top of the form-handling section in `js/main.js`.

## Adding your own photos
1. Drop new images into the `pictures/` folder.
2. In `gallery.html` (or `training.html`), copy one `<div class="gallery-item ...">` block and update:
   - `src` and `data-full` — path to your new image
   - `data-category` — `matches`, `team`, `trophies`, or `events` (controls the filter tabs)
   - `alt` and the overlay `<span>` — a short caption

## How the registration form works
There's no backend/server. On submit, `register.html` builds a WhatsApp message from the form fields and opens `wa.me/<number>` with the message pre-filled — the parent just hits send. `contact.html` does the same but opens the visitor's email app via `mailto:`. If you'd rather use a proper form backend (Netlify Forms, Formspree, Google Forms) later, that's a straightforward swap in `js/main.js`.

## Deploying
- **Netlify / Vercel:** drag-and-drop the whole folder (or connect a Git repo) — no build command needed.
- **GitHub Pages:** push this folder to a repo and enable Pages on the `main` branch.
- **Any shared hosting:** upload the folder via FTP; `index.html` is the entry point.

## Tech used
Plain HTML/CSS/JS — no frameworks or build tools. Font Awesome (CDN) for icons, Google Fonts (Anton + Poppins) for typography. All animations (scroll reveals, counters, hero slideshow, lightbox, mobile menu) are hand-written in `js/main.js` / `css/style.css`.
