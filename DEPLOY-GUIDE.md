# Deploy guide — Around Melbourne Tours (aroundmelbournetours.com)

Static site, GitHub Pages hosting (free). Nothing to deploy is done yet — this
guide is for Monica (or whoever holds the GitHub account) to follow at the end.
The old site is a broken iframe over vishal32.github.io/ARTOURS/ — this replaces
it entirely. Do NOT edit the old vishal32 site.

## What you need
- A GitHub account (any account you control — do not use the vishal32 account
  unless you own it).
- Access to the domain DNS for aroundmelbournetours.com (wherever the domain
  is registered — Porkbun or similar).

## Step 1 — Create the repo
1. Go to github.com → New repository.
2. Name: `around-melbourne-tours` (any name works).
3. Public. Do NOT tick "Add a README" (keep the repo empty to start).
4. Create repository.

## Step 2 — Upload these files
Upload everything in this folder, keeping the folder structure exactly as-is:
- `index.html`, `tours.html`, `terms.html`
- `styles.css`, `script.js`
- `sitemap.xml`, `robots.txt`, `CNAME`
- `assets/img/` (logo + 4 photos)

Easiest way: on the repo page, click "uploading an existing file" and drag
the whole folder in. Or use GitHub Desktop / `git push` if you use git.

## Step 3 — Turn on GitHub Pages
1. Repo → Settings → Pages.
2. Source: "Deploy from a branch".
3. Branch: `main`, folder: `/ (root)`. Save.
4. Wait a few minutes. GitHub will show a live URL like
   `https://<your-username>.github.io/around-melbourne-tours/`.
5. Open that URL and check: the home page loads, the 5 tours show the right
   prices, and Book Now opens the FareHarbor booking list ("AR Luxury Tours").

## Step 4 — Point the domain (Monica does this at the end)
1. In the Pages settings, under "Custom domain", enter
   `aroundmelbournetours.com` and save. (The `CNAME` file in the repo already
   contains this name — GitHub reads it automatically.)
2. At your domain registrar, set the DNS records GitHub tells you to use.
   GitHub Pages custom domains use A records to GitHub's IPs and/or a CNAME
   to `<your-username>.github.io` — copy the exact records from the Pages
   settings page, do not guess them.
3. Wait for DNS to spread (usually minutes, up to a few hours). Then open
   https://aroundmelbournetours.com/ and check it shows the NEW site
   (hero: "Private Melbourne tours, built around your group.").
4. In Pages settings, tick "Enforce HTTPS" once the certificate is issued.

## Step 5 — Check the booking flow end to end
1. On the live site, click Book Now on a tour.
2. The FareHarbor booking list should open ("AR Luxury Tours").
3. Pick a tour and a date and confirm availability shows. Do NOT complete a
   real paid booking to test — stop at the date/price step unless you are
   making a genuine booking.

## If something looks wrong
- Old site still showing: DNS has not spread yet, or the old iframe host is
  still pointed at the domain. Check the DNS records in Step 4.
- Book Now does nothing: check the FareHarbor embed URL is
  `https://fareharbor.com/embeds/book/aroundmelbournetours/` — it is already
  in every button on this site.
- Prices wrong on the site: prices come from FareHarbor. Fix the price in
  FareHarbor (do not edit the site to a different number) and the site will
  need the matching "From" price updated by hand — the site does not pull
  prices live from FareHarbor.

## Files in this folder
- `index.html` — home page (hero, 5 bookable tours, more-private-tours enquiry list, about, contact)
- `tours.html` — tours page (same 5 bookable tours)
- `terms.html` — Terms and Conditions (placeholder — full terms are those shown in FareHarbor at booking)
- `styles.css`, `script.js` — design and small interactions (mobile menu, scroll reveal)
- `assets/img/` — AR Tours logo + 4 real Great Ocean Road photos (Wikimedia Commons, CC BY-SA 4.0)
- `sitemap.xml`, `robots.txt`, `CNAME` — SEO + domain files
- `BUILD-SUMMARY.md` — what was built and what could not be verified
