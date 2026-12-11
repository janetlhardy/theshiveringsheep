# The Shivering Sheep — Project Notes

## Business Overview
- **Business name:** The Shivering Sheep
- **Products:** Hand-knit and felted bags and purses
- **Physical location:** Victoria, BC
- **Selling channels:** Website (display only) + in person at shows. Card payments at shows go through
  the **We're Cured! Shopify POS** as a **Custom sale** named "Sheep – bag name" (decided 2026-12-01;
  no separate payment account). Customers' card statements say WE'RE CURED!, so a sign by the reader
  explains it. Bring a cash float and accept e-transfers as backup
- **Instagram:** @the_shivering_sheep
- **Website email:** janet@theshiveringsheep.ca

---

## Website

### Files
- **Location on computer:** `/Users/knitwit1/website/theshiveringsheep/`
- **Main file:** `index.html`
- **GitHub repo:** https://github.com/janetlhardy/theshiveringsheep

### Design
- Dark purple/black background
- Single file: `index.html`
- Photos stored in `images/` subfolder
- Two sections: Purses (35 cards) and Totes (32 cards) — counts as of 2026-11-23
- Hover pop effect on cards, swipe/drag carousel for photos

### Web Hosting
- **Service:** Live at theshiveringsheep.ca (details to be confirmed with Janet)

### File Structure
```
theshiveringsheep/
├── index.html          ← the entire website
├── images/             ← all product photos (.jpeg)
├── PROJECT_NOTES.md    ← this file
```

### Price & stock changes
- **2026-11-23** (while packing for the December show, after rethinking size and work involved):
  Tangerine Dream, Sunflower and Hypnotic $150 → **$175**; Mondrian and Shadow Play $125 →
  **$150**. **Petit Pois removed** (given to Janet's daughter's friend) and its photos deleted.

---

## Domain Names

**theshiveringsheep.ca** — registered and live.

| Fact | Value |
|---|---|
| Registrar | **Namecheap** (via Go Get Canada, their .ca partner — `.ca` domains must be sold through a Canadian registrar, so seeing that name is normal) |
| Registered | 2026-03-17 |
| **Expires** | **2027-03-17** |
| Nameservers | `dns1.registrar-servers.com` / `dns2.registrar-servers.com` (Namecheap's) |
| Email hosting | **Namecheap Private Email** (`mx1`/`mx2.privateemail.com`) |

⚠️ **Everything to do with this domain — the domain itself and the email — is Namecheap.**
There is no Zoho, no GoDaddy, no other provider involved. See the scam note below.

---

## Print Materials (added 2026-09-14)

For the **December craft show**. Files are in `print-materials/`, kept off the public site by
`_config.yml`. Full ordering instructions are in `print-materials/README.md`.

| Piece | Order as | File to upload |
|---|---|---|
| Business cards | 3.5 × 2 in, **double-sided** | `business-cards.pdf` |
| Booth banner | Vinyl banner **6 ft × 2 ft**, hemmed with grommets | `booth-banner.pdf` |
| Table sign with QR code (print at home) | 5 × 7 in on letter card stock with cut marks; QR to theshiveringsheep.ca, plus the email address. Tested to scan | `table-sign-print-at-home.pdf` (`table-sign.pdf` has bleed, for ordering) |
| Show price list (print at home) | Letter, 7 pages: every bag with photo, price, sold box, plus blank rows and a sign for the card reader | `show-price-list.pdf` (rebuild from `show-price-list.html` if bags or prices change) |

Both match the website — Caveat wordmark in the pink/purple/turquoise gradient on `#0D0020`.

**What's deliberately not on them:**

- **No Instagram.** Janet doesn't post there, and a handle leading to an empty feed reads worse
  than no handle at all.
- **No QR code on the banner.** Hung behind a table it's too far from anyone's phone to focus on.

**Why this is modest:** The Shivering Sheep is **clearing existing stock** — a large collection of
bags and purses, with no plans to make more. So the print pieces do the minimum useful job (say the
name, show the work, point at the website) rather than building a brand that isn't going to be
continued. Worth remembering before suggesting any more marketing spend here.

---

## Booth layout for shows (planned 2026-12-09)

First time showing the bags, at the December 2026 gift show. Booth about **8 ft along the aisle × 6 ft deep**.

- **Shallow V, open to the aisle:** the four black grid walls (6 ft × 2 ft, very steady on their own,
  no zip ties needed) stand two per side, angled forward from the back centre about a third of the way
  towards the front. Each panel can sit slightly apart or overlap the next, so the feet (8 in front
  and back) don't bump. Keep gaps small so shoppers don't see through to the bins.
- **Banner** hangs on the back wall, above the point of the V.
- **No venue table.** A table across the front would put the totes out of reach, and felted bags
  sell by touch.
- **Totes** hang one per S-hook, never overlapping, about 2 across × 3 down per panel. **Purses** sit
  on grid shelves at waist to eye height, stuffed so they stand. Nothing in the bottom foot.
- **Show about half the bags**, arranged by colour like a rainbow; restock from bins hidden in the back
  corners behind the V (drape the black tablecloth over them).
- Bright carpet in the middle; Janet at a front corner with the card reader and the price list.
  Bring a mirror. Price tags on every bag. Mark the grid feet so no one trips.
- Practise once at home on an 8 × 6 ft area taped out on the floor.

## Outstanding To-Dos
- [x] Decide on products/business focus
- [x] Build website
- [x] Set up Instagram
- [x] Set up business email
- [x] Decide on web hosting ✅ — site is live
- [x] Register domain name(s) ✅ — theshiveringsheep.ca via Namecheap
- [ ] Add descriptions to purse cards
- [ ] Add double-handle main photo for Chartreuse/Lavender tote
- [ ] Take more photos of Twilight and add to website
- [x] Business card and booth banner for the December show ✅ (2026-09-14) — `print-materials/`
- [x] Reprice five bags and remove Petit Pois ✅ (2026-11-23)
- [ ] Add Janet's new bags to the site (photos, names, descriptions, prices)

---

## Accounts Summary

| Service | Purpose | Login | Password |
|---|---|---|---|
| Instagram | @the_shivering_sheep | To be confirmed | Dashlane |
| Namecheap | Domain registrar + email hosting for theshiveringsheep.ca | To be confirmed | Dashlane |
| Website email | janet@theshiveringsheep.ca (Namecheap Private Email) | To be confirmed | Dashlane |

---

## ⚠️ Scam awareness — fake domain renewal emails

**2026-08-27:** An email arrived from **zohobooks.com** saying the domain needed renewing.
**It was phishing.** Three things gave it away, and they're worth knowing for next time:

1. **Wrong company.** The domain and the email are both **Namecheap**. Zoho has no connection to
   this domain at all — and Zoho *Books* is accounting software that doesn't sell domains to anybody.
2. **Wrong date.** The domain doesn't expire until **March 2027**. A renewal notice arriving 18
   months early is a manufactured emergency.
3. **Unasked for.** Real renewal notices come from the company you actually pay.

Nothing was clicked and no password was entered, so no action was needed.
**Janet has confirmed she has no Zoho account of any kind** — so anything claiming to be Zoho,
about any subject, is junk and can be deleted on sight.

**Rules:**
- **Never click a link in a domain or email renewal message.** Type `namecheap.com` yourself, or
  open it from Dashlane, and check the account directly. This takes ten seconds and is always safe.
- **Expect more of these.** `.ca` ownership records are partly public, so scammers scrape them and
  send fake renewal notices in bulk. Knowing your registrar is Namecheap makes them obvious.
- **Losing a domain login is serious** — whoever holds it can redirect both the website and the
  email. It deserves the same care as the Shopify password.

_(The We're Cured! folder has a companion note, `SECURITY_NOTES.md`, covering scams that arrive
through the shop.)_
