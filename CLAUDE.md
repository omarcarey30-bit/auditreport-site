# auditreport.co website

Static marketing site for Omar Martin's inventory, forecasting and automation consulting. Hosted on GitHub Pages from `main` (repo root). Pushing to `main` deploys in about 1 minute.

## Files
- `index.html` main page (hero, services, industries tabs, sample report, how it works, about, FAQ, contact form)
- `audits.html` secondary offer: competitor audits for contractors ($297)
- `privacy.html`, `thanks.html`, `404.html`
- `styles.css` shared styles for every page
- `plex-*.woff2` self-hosted IBM Plex Sans (do not reintroduce Google Fonts or any third-party requests)
- `CNAME` must contain `auditreport.co`. Never delete or change it.
- `robots.txt`, `sitemap.xml`

Keep everything flat at the repo root. No build step, no frameworks, no npm.

## Contact form
- Posts to Formspree: `https://formspree.io/f/mdegqvok` (public endpoint, not a secret)
- JS sends in the background; on failure it shows a "send it by email instead" fallback with a prefilled mailto. Keep that fallback.
- Spam trap field is `_gotcha`.
- If the form provider changes, update the "Who else handles it" section of `privacy.html` too.

## Copy rules
- Never use em dashes. Use commas, colons, parentheses or periods.
- Plain language, sentence case, no buzzwords, no invented stats, testimonials or client names.
- Do not name Omar's employer or any client without his explicit OK.
- Prices: data check is US$250, credited toward Phase 1 within 30 days. Phase 1 is quote-only. All prices in USD.

## Before pushing
1. Preview locally: `python3 -m http.server 8000`, then check desktop and a ~390px phone width.
2. No horizontal scroll on mobile, no console errors, no external requests except Formspree on submit.
3. Commit with a clear message and push to `main`.
4. After ~60 seconds confirm the live page updated: `curl -s https://auditreport.co/ | shasum` vs local `shasum index.html`.

## Do not touch
- DNS (Namecheap) or GitHub Pages settings. Email (Google Workspace MX, SPF, DKIM, DMARC) depends on DNS.
