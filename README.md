# Varsha & Mohit — wedding website

Static site for varshawedsmohit.in, hosted on Netlify.

- `index.html`, `app.js` — the site (built from the Claude Design mockup; rendered with Preact, `assets/preact.min.js`, MIT licence in `assets/preact-LICENSE.txt`).
- `assets/` — music, icon, share image.
- Forms and photo uploads go to the Google Apps Script web app (see `API` in `app.js`), which writes to the Google Sheet and Drive folders.
