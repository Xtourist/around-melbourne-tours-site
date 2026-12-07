# Build summary — Around Melbourne Tours replacement site
Built 2026-12-07. Ready to deploy on GitHub Pages. NOT deployed anywhere.
Live site and FareHarbor were NOT touched.

## Files
- `index.html` — home page: hero, 5 bookable tours, "More private tours" enquiry list, About, Contact
- `tours.html` — tours page with the same 5 bookable tours
- `terms.html` — Terms and Conditions (placeholder — full terms are those shown in FareHarbor at booking)
- `styles.css` — navy + gold design, hand-rolled, no framework
- `script.js` — mobile nav, sticky header, scroll reveal, footer year
- `sitemap.xml`, `robots.txt`, `CNAME` (contains `aroundmelbournetours.com`)
- `assets/img/logo.png` — real AR Tours logo (transparent PNG)
- `assets/img/twelve-apostles.jpg`, `loch-ard-gorge.jpg`, `bay-of-islands.jpg` — real photos, Wikimedia Commons, CC BY-SA 4.0 (credited in footer)
- `DEPLOY-GUIDE.md` — repo → Pages → DNS steps for Monica to follow at the end

## Bookable tours (the ONLY ones listed as bookable — verified live in the FareHarbor modal 2026-12-07, "From" prices in AUD)
1. Great Ocean Road Private Luxury Tour — From $1,713.64
2. Great Ocean Road Small-Group Tour — From $209.85
3. Phillip Island Tour — From $209.85
4. Great Ocean Road Tour — From $209.85
5. Private Transfers — From $1,000.00

Every Book Now button (14 across index + tours, plus nav/hero) links to
`https://fareharbor.com/embeds/book/aroundmelbournetours/` and the standard
FareHarbor lightframe script (`https://fareharbor.com/embeds/api/v1/?autolightframe=yes`)
is included on index.html and tours.html, so the booking list opens on-site.
The per-item FareHarbor URLs were not invented — all buttons go to the single
booking list, which is the verified public embed URL.

## "More private tours" section (enquiry only — no prices, no Book Now)
17 tours named with an "Ask us" mailto link: GOR Private Reverse, Penguin
Parade Private, Puffing Billy & Penguin Private, Customisable Day Tour, GOR
Glimpse, Grampians, 3-Day GOR, Dandenong & Puffing Billy, Cruise Shore
Excursion, Yarra Valley Wine, Mornington Peninsula, Melbourne City Highlights,
Sovereign Hill & Ballarat, 2-Day GOR & Grampians, Shipwreck Coast, GOR Deep
Dive, Twelve Apostles Helicopter Option.

## What was deliberately NOT done
- No testimonials, star ratings, "best", "trusted by thousands", "Certificate
  of Excellence" or similar unverified claims anywhere on the site.
- No AI-generated images of named venues. Phillip Island and Private Transfers
  use plain CSS gradient placeholders because no real photo was available in
  the workspace for them — swap in Monica's real photos when available.
- No durations, inclusions or itineraries invented: descriptions are one plain
  sentence each, using only verified facts (12 Apostles / Loch Ard Gorge for
  GOR, Penguin Parade for Phillip Island, airport/hotel for transfers, max 11
  for the small-group tour).
- Terms page is a labelled placeholder — it says the booking terms shown in
  FareHarbor at booking apply. It does not invent cancellation/refund terms.

## Verification done locally (2026-12-07)
- Served with a local HTTP server: index.html, tours.html, terms.html,
  styles.css, script.js, sitemap.xml, robots.txt, CNAME and all 4 images
  returned HTTP 200.
- HTML tag balance checked for all 3 pages — no unclosed/stray tags.
- Grep check: 14 Book Now links to the FareHarbor URL; 0 occurrences of the
  old site's copy or claims (no "Certifcate", no "Travellers' Choice 2025",
  no 777artours@gmail.com, no AU$300 / AU$5, no "Best price guarantee",
  no "Superb 5.0").
- Contact details on site: +61 400 044 004, info@theartours.com,
  52 Spencer Street, Melbourne VIC 3000, Mon–Sat 8.00–18.00.

## Could not verify / still needed
- The FareHarbor lightframe script was included but NOT tested against the
  live FareHarbor modal in a browser — the plain links to the booking URL
  work regardless, so booking is not dependent on the script.
- Whether "From $1,713.64" etc. are per-group or per-person prices — the site
  does not state either; the booking system shows the exact price at booking.
  If Monica confirms per-group/per-person, the cards can be labelled.
- The 17 "more private tours" are not in FareHarbor yet — they stay enquiry-only
  until added there (needs the FareHarbor login, still not in the Secure Vault).
- No real Phillip Island or transfers photo — placeholders used (see above).
- Deploy step (GitHub repo + Pages + DNS) is Monica's at the end, per
  DEPLOY-GUIDE.md. Nothing has been deployed.
