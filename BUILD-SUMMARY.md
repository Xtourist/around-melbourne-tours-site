# Build summary — Around Melbourne Tours replacement site
Built 2026-12-07, corrected later the same day to match the FareHarbor
dashboard audit. Ready to deploy on GitHub Pages. NOT deployed anywhere.
Live site and FareHarbor were NOT touched.

## Files
- `index.html` — home page: hero, 19 bookable tours (6 original + 13 added 2026-12-07), Transports section (5 bookable
  transfers + enquiry-only lines), "More private tours" enquiry list (now 4 tours still not bookable online), About, FAQ, Contact
- `tours.html` — tours page with the same 19 bookable tours + Transports section (5 bookable transfers + enquiry-only lines)
- `terms.html` — Terms and Conditions (placeholder — full terms are those shown in FareHarbor at booking)
- `styles.css` — navy + gold design, hand-rolled, no framework (plus
  `.tour-meta`, `.avail-note`, `.faq-list`/`.faq-item` styles)
- `script.js` — mobile nav, sticky header, scroll reveal, footer year
- `sitemap.xml`, `robots.txt`, `CNAME` (contains `aroundmelbournetours.com`)
- `assets/img/logo.png` — real AR Tours logo (transparent PNG)
- `assets/img/twelve-apostles.jpg`, `loch-ard-gorge.jpg`, `bay-of-islands.jpg` — real photos, Wikimedia Commons, CC BY-SA 4.0 (credited in footer)
- `DEPLOY-GUIDE.md` — repo → Pages → DNS steps for Monica to follow at the end

## Bookable tours (corrected 2026-12-07 to the FareHarbor DASHBOARD audit —
## "From" prices in AUD, grid From price which includes fees)
1. Great Ocean Road Private Luxury Tour — From $1,713.64 — up to 7 guests, $1,625 base, 12h, 7:30am–7:30pm
2. Great Ocean Road Small-Group Tour — From $209.85 — $199 per person, 12h, 7:30am–7:30pm — Book Now uses the one verified per-item link items/672537/
3. Puffing Billy & Dandenong Ranges Private Luxury Day Tour — From $1,581.82 — up to 6 guests, $1,500 base, 8h, 8:30am–4:30pm
4. Phillip Island Penguin Parade Private Luxury Day Tour — From $2,108.04 — up to 6 guests, $1,999 base, 9h, 1pm–10pm
5. Private Transfers / Pick-Up & Drop-Off (Melbourne & Airport) — From $263.64 — 1–5 guests, $250 base, 2-hour slots, 6am–6pm
6. Private Tour Around Melbourne — From $2,108.04 — $1,999 / $2,500 tiers, 10h,
   8am and 11am starts — Book Now uses verified per-item link items/750994/
   (fixed 2026-12-07: Monica is now Director in FareHarbor; the item was added
   to the Default Booking Flow and price preview enabled, so it now appears on
   the public booking page; bookable from 8 Dec 2026, daily 8am + 11am,
   capacity 3)
7. Airport Transfer — Melbourne Airport to CBD Hotel — From $263.64 — $250
   (1–5 guests) / $350 (6–12 guests) base, 2h — items/778509/
8. Airport Transfer — Tullamarine to Avalon Airport — From $369.09 — $350 /
   $450 base, 2h — items/778510/
9. Winery Transfer — Hotel to Yarra Valley Winery — From $369.09 — $350 /
   $450 base, 8h — items/778511/
10. Golf Course Transfer — Hotel to Golf Course — From $316.36 — $300 / $400
    base, 8h — items/778512/
11. Point-to-Point Transfer — Anywhere in Melbourne — From $263.64 — $250 /
    $350 base, 2h — items/778513/

All 11 items are live in FareHarbor (AR Luxury Tours, aroundmelbournetours)
and on the public booking page
`https://fareharbor.com/embeds/book/aroundmelbournetours/items/?full-items=yes`
(11 items total). The 5 new transfers were created 2026-12-07 after Monica
was upgraded to Director; all are Active, online booking On, Default Booking
Flow, price preview ON.

Every Book Now button links to
`https://fareharbor.com/embeds/book/aroundmelbournetours/` (with
`?full-items=yes` on the Small-Group per-item link) and the standard
FareHarbor lightframe script (`https://fareharbor.com/embeds/api/v1/?autolightframe=yes`)
is included on index.html and tours.html, so the booking list opens on-site.
No per-item FareHarbor URLs were invented except the one verified example
above (items/672537/).

## Correction note — the first build was wrong, this is the fix
The first build (2026-12-07 morning) copied the OLD site's public FareHarbor
popup, which showed "Phillip Island Tour From $209.85", "Great Ocean Road
Tour From $209.85" and "Private Transfers From $1,000". NONE of those match
the FareHarbor dashboard audit later that day (read-only, company AR Luxury
Tours): there is no $209.85 Phillip Island tour and no $209.85 Great Ocean
Road Tour item in the dashboard, Phillip Island Private is $2,108.04, and
Private Transfers is From $263.64. The popup prices are NOT used anywhere on
the site now, and the two phantom tours were removed. The discrepancy between
the popup and the dashboard is still unresolved — check the live booking page
against the dashboard before launch.
The first build also missed the Puffing Billy & Dandenong Ranges tour and the
Phillip Island Private tour, and wrongly said the Private Luxury tour took
up to 11 guests (it is up to 7). All fixed in this revision.

## Private / offline drafts — NOT listed as bookable
Great Ocean Road Private Luxury Tour (copy) x2 ($1,025, inactive), Melbourne
Wine Tasting Tour, Sunset City Tour, 3-Day Great Ocean Road Adventure, and a
second Private Tour Around Melbourne — no prices set. They stay off the site
until Monica decides to price, schedule and publish them.

## Transports section (index + tours)
Five transfers are bookable online with Book Now buttons to their verified
per-item FareHarbor URLs (items/778509/–778513/, above). The enquiry-only
lines that remain, all "Ask us for a quote" with a mailto link — no prices
invented, no fake Book Now: Werribee → Melbourne Airport (Tullamarine);
Werribee → Avalon Airport; west side of Melbourne → airport (Werribee,
Tarneit, Truganina, Point Cook, Hoppers Crossing, Footscray, Sunshine);
school transfers; party transfers Geelong ↔ Melbourne CBD; limousine hire.
Fleet note: 5-seater up to 5 guests, 12-seater for 6–12. School, Geelong
party and limousine transfers still have NO approved prices — do not list
prices for them until Monica gives them.

## SEO + AEO
- Title + meta description on index and tours pages (tours page updated to
  name Puffing Billy, Phillip Island Private and Private Tour Around Melbourne).
- JSON-LD on index: LocalBusiness (name Around Melbourne Tours, phone
  +61 400 044 004, 52 Spencer Street, Melbourne, info@theartours.com) plus a
  FAQPage schema answering: private GOR price, airport transfers, vehicle
  sizes, how to book — all answers from verified facts only. The same four
  questions are also shown as a visible FAQ section on the home page.
- sitemap.xml verified — still accurate (index, tours, terms; Transports and
  FAQ are sections on those pages, not new pages).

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
- Per-group vs per-person is now labelled from the audit where known:
  Small-Group is $199 per person; the private tours show a single price for
  the group size stated (up to 7 / up to 6 / 1–5 guests). The booking system
  shows the exact price at booking.
- The 17 "more private tours" are not in FareHarbor yet — they stay enquiry-only
  until added there (needs the correct FareHarbor login — the one saved on
  7 Dec was rejected by FareHarbor; Monica signed in herself for the audit).
- No real Phillip Island, Puffing Billy or transfers photo — gradient
  placeholders used (see above). Swap in Monica's real photos when available.
- Private Tour Around Melbourne availability: RESOLVED 2026-12-07 — bookable
  from 8 Dec 2026, daily 8am + 11am, capacity 3; added to Default Booking Flow
  with price preview ON; now live on the public booking page and on this site
  with a Book Now button (items/750994/).
- Deploy step (GitHub repo under Xtourist + Pages + DNS) is in progress
  separately; the new site must be re-uploaded from this corrected version,
  not the first build. Nothing has been deployed.

## Update 2026-12-07 17:03 — 5 new transfers live + Private Tour fixed
- Monica is now Director in FareHarbor (upgraded via Rahul's login). Item
  750994 fixed (Default Booking Flow + price preview) and live at From
  $2,108.04; site card changed from "Ask Us" to Book Now (items/750994/),
  availability note removed.
- 5 new transport items live in FareHarbor and added as bookable cards in the
  Transports section on both pages (items/778509/–778513/): Airport → CBD
  Hotel From $263.64, Tullamarine → Avalon From $369.09, Winery From $369.09,
  Golf From $316.36, Point-to-Point From $263.64. The five matching
  enquiry-only lines were removed from the Transports list (no duplication);
  Werribee, west-side, school, Geelong party and limousine lines stay
  enquiry-only. FAQ "How do I book a transfer?" updated on both pages.
- Files NOT yet re-uploaded to the Xtourist repo — upload needed before these
  changes go live on the preview link.

## Update 2026-12-07 14:34 — transfer markets (Monica approved)
- Transports section expanded on both pages: Werribee → Tullamarine/Avalon, west-side suburbs (Werribee, Tarneit, Truganina, Point Cook, Hoppers Crossing, Footscray, Sunshine) → airport, school transfers, Geelong ↔ Melbourne CBD party transfers, limousine hire — all enquiry-only "Ask us for a quote", no prices invented, no fake Book Now.
- FAQ expanded (10 Q&As on index, 7 on tours) with matching FAQPage JSON-LD; titles/meta now cover airport transfers, Werribee, Geelong. No 24/7, flight-tracking, meet-and-greet, rating or experience claims added.
- Tour prices unchanged (6 bookable tours at audit prices). Files NOT yet re-uploaded to the Xtourist repo — upload needed before these changes go live on the preview link.

## Update 2026-12-07 19:39 — 13 more tours live + listed
- All 13 tours below were verified live on the public FareHarbor booking page
  (24 items total, checked 2026-12-07 19:38 AEDT) and added as bookable cards
  with Book Now buttons to their verified per-item URLs, on both pages.
  Existing cards and prices unchanged.
12. Puffing Billy & Penguin Parade Private Day Tour — From $1,479.53 — items/778514/ — 12h
13. Private Customizable Day Tour — From $1,183.20 — items/778515/ — 10h
14. Grampians Private Day Tour — From $2,161.82 — items/778516/ — 12.5h
15. Great Ocean Road Glimpse Private Tour — From $1,212.73 — items/778517/ — 6h (does not visit the Twelve Apostles — stated on the card)
16. Private Cruise Shore Excursion — From $1,740 — items/778519/ — 7h, from Station Pier
17. Mornington Peninsula Private Tour — From $1,529.09 — items/778520/ — 10h, Hot Springs tier $1,850
18. Sovereign Hill & Ballarat Private Tour — From $1,529.09 — items/778522/ — 8h (no photo yet — Monica's real photos still needed; no stock/AI image used)
19. 2-Day Great Ocean Road & Grampians Private Tour — From $3,690.91 — items/778523/ — 2 days
20. Shipwreck Coast Private Day Tour — From $2,056.36 — items/778524/ — 11h (Bay of Islands photo)
21. Great Ocean Road Deep Dive Private Tour — From $2,056.36 — items/778526/ — 12h, reverse + Otways (Twelve Apostles photo)
22. 3-Day Great Ocean Road Adventure — From $5,220 — items/752372/ — 3 days, small group of 5
23. Melbourne Wine Tasting Tour — From $1,740 — items/752370/ — 9h, Yarra Valley
24. Sunset City Tour — From $1,212.73 — items/752371/ — 8h, half-day $1,150 / full-day $1,550
- 2-Day and 3-Day cards say "Overnight accommodation and meals arranged to suit
  your group" — they do NOT claim accommodation or meals are included.
- Photos: real Wikimedia photos used only where accurate (Bay of Islands for
  Shipwreck Coast, Twelve Apostles for Deep Dive). Glimpse uses a gradient
  placeholder, not a Twelve Apostles photo, because it does not visit them.
  All other new cards use gradient placeholders — no AI/stock venue images.
- The index "More private tours" enquiry list was trimmed to the 4 tours still
  not bookable online: GOR Private Reverse, Penguin Parade Private, Dandenong
  & Puffing Billy Private, Twelve Apostles Helicopter Option (add-on).
- Files NOT yet re-uploaded to the Xtourist repo — upload needed before these
  changes go live on the preview link.

## Media update — 2026-12-07 (real photos + videos, local only, not yet uploaded)

All photos/videos are genuine Wikimedia Commons photographs and footage of the
actual places, per `~/workspace/fareharbor-around-melbourne/media/MANIFEST.md`
(full credits there). Photos were web-optimised on copy (max 1600px wide,
quality 82); videos copied as-is. `peninsula-hot-springs.jpg` was NOT copied
(600x450, too small for a card).

- Cards now with real photos (both pages): Puffing Billy & Dandenong
  (puffing-billy-steam.jpg), Phillip Island Penguin Parade (penguin-parade.jpg),
  Private Transfers (melbourne-skyline.jpg), Puffing Billy & Penguin Parade
  (puffing-billy-train.jpg), Customizable (melbourne-skyline.jpg), Grampians
  (boroka-lookout.jpg), Glimpse (split-point-lighthouse.jpg — NOT a Twelve
  Apostles photo), Cruise Shore Excursion (station-pier-cruise-ship.jpg),
  Mornington Peninsula (arthurs-seat-lookout.jpg), 2-Day (mackenzie-falls.jpg),
  3-Day (pinnacle-grampians.jpg), Wine Tasting (domaine-chandon-vineyard.jpg),
  Sunset City (royal-arcade.jpg), Airport Transfer MEL→CBD and Tullamarine→
  Avalon (melbourne-airport.jpg). Shipwreck Coast keeps Bay of Islands;
  Deep Dive keeps Twelve Apostles.
- New "Watch" section on index.html (after the tours grid): two videos with
  controls, preload="none", no autoplay — puffing-billy-train.webm (poster:
  puffing-billy-train.jpg) and great-ocean-road-coast.webm (poster:
  twelve-apostles.jpg). Videos live in assets/video/.
- Footer now credits "Photos: Wikimedia Commons contributors (CC BY / CC BY-SA)
  — see the media manifest for credits" alongside the existing Great Ocean
  Road photo credit.
- Still without a photo: Sovereign Hill & Ballarat (venue gate — Monica's own
  real photos only). Still gradient placeholders: Private Tour Around Melbourne,
  Winery Transfer, Golf Course Transfer, Point-to-Point Transfer.
- Files NOT yet re-uploaded to the Xtourist repo — upload needed before these
  changes go live on the preview link.
