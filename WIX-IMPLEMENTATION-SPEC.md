# In Form Soccer — Wix Implementation Spec

This document tells you (or a developer) exactly how to rebuild the HTML prototype inside the Wix Editor, section-by-section. Pair it with the prototype files (`index.html`, `programs.html`, `coaches.html`, `contact.html`) to see each section visually.

---

## 1. Global brand system

Set these **site-wide** in Wix before editing any page. Wix → Site Design → Colors & Text.

### Color palette

| Token | Hex | Use |
|---|---|---|
| Primary Navy | `#2B5672` | Page headers, nav, footer background, section backgrounds |
| Navy Dark | `#1E3D52` | Dark section backgrounds, hover states |
| Navy Darker | `#132735` | Top bar, final footer, video overlay |
| Primary Blue | `#116DFF` | CTA buttons, active nav underline, links |
| Blue Hover | `#0A56CC` | Button hover state |
| Accent Teal | `#00D084` | Headline accents, checkmarks, "Book a Session" primary CTA |
| Charcoal | `#303030` | Body text |
| Grey 50 | `#F8F9FA` | Alternating section background |
| Grey 100 | `#F0F0F0` | Card borders, dividers |
| White | `#FFFFFF` | Card backgrounds, primary text on dark sections |

### Typography

- **Headers (H1–H3):** Helvetica Neue Bold (or Inter Bold, or Poppins Bold as a modern alternative). Weight 800–900. Letter-spacing -0.01em.
- **Body:** Helvetica Neue, Arial, sans-serif. Size 17px, line-height 1.6.
- **Buttons:** UPPERCASE, letter-spacing 0.03em, weight 700.

### Button styles (save as Wix "Button Themes")

- **Primary Button:** Fill `#116DFF`, text white, 14px 28px padding, border-radius 999px (fully pill-shaped), uppercase, weight 700. Hover: fill `#0A56CC`.
- **Accent Button:** Fill `#00D084`, text `#132735`, same shape. Use this for "Book a Session" and "Book a Free Assessment."
- **Ghost (on dark):** Transparent fill, 2px border white, text white. Hover: fill white, text `#2B5672`.
- **Ghost (on light):** Transparent fill, 2px border `#2B5672`, text `#2B5672`.

---

## 2. Global top bar + header

### Top bar (strip at very top of every page)

- Background `#132735`, text `#CFD8DF`, font size 14px, padding 8px.
- Left side: "📍 Vaughan, ON — Serving the GTA" · phone number
- Right side: Instagram · Facebook · YouTube links

### Header nav (sticky)

- Background white, 1px bottom border `#F0F0F0`.
- Left: Logo (your real logo image) + wordmark "IN FORM SOCCER".
- Center: Home · Programs · Coaches · Camps · Contact.
- Right: **Primary button** "Book Now" linking to your Wix Bookings page.
- Active page: blue underline 3px thick beneath the nav link.

### Global footer

- Background `#132735`, text `rgba(255,255,255,0.78)`.
- 4-column layout: Brand blurb + social icons · Programs links · Company links · Contact info.
- Bottom bar: copyright left, service-area line right.

---

## 3. Homepage — section-by-section

### Section 1 — Hero

- **Background:** 1080p training reel on loop, muted, autoplay. Upload to Wix Video or use Wix Video Masking. If you don't have a video yet, use a high-quality still image of a coaching session with a dark gradient overlay (left-to-right, 60% opacity).
- **Overlay:** Linear gradient, `rgba(19,39,53,0.55)` on top of `rgba(19,39,53,0.75)`.
- **Content — left column (55%):**
  - Kicker pill: "⚽ VAUGHAN · MARKHAM · RICHMOND HILL" (teal text on semi-transparent teal background)
  - H1 (white, 72px desktop / 40px mobile, weight 900):
    "**Train Like a Pro. Play With Confidence.**" — set "Play With Confidence." in teal `#00D084`.
  - Subhead (white 85% opacity, 19px):
    "Private & small-group soccer training for youth players (U6–U18) across the GTA. Led by former Canadian Professional Soccer League athletes with National & Provincial coaching licenses."
  - Two CTAs side-by-side: Accent "Book a Session" (primary action → Wix Bookings) + Ghost "See Programs & Pricing" (anchor scroll → #programs).
  - Stats row (3 columns): "15+ Years coaching youth" · "500+ Players developed" · "CPSL Pro-experienced coaches". Numbers in teal, 32px, weight 900. Labels white 70% opacity, 13px.
- **Content — right column (45%):** Video thumbnail / play button visual. Aspect ratio 4:5, rounded 16px corners, large box-shadow.
- **Min height:** 88vh desktop, auto on mobile.

### Section 2 — Trust bar

- Background `#132735`, 44px vertical padding.
- 5 checkmark items evenly spaced: "National & Provincial Licensed · Former CPSL Professionals · OPDL Preparation · Ages U6–U18 · Serving All of the GTA"
- Each checkmark: 22px teal circle with dark navy checkmark inside.

### Section 3 — Who we coach (age pathway)

- Background `#F8F9FA`, 96px vertical padding.
- Eyebrow: "WHO WE COACH" (teal, 12px, uppercase, letter-spacing 0.18em)
- H2 (centered, navy): "Development pathways for every age & ambition"
- Intro text below H2, 17px grey 700, max 720px wide.
- 4-column card row: U6–U8 / U9–U12 / U13–U15 / U16–U18. Each card: 2px light grey border, 26px padding, navy age label (21px weight 900), grey description (14px).
- On hover: border turns blue, translateY -3px.

### Section 4 — Programs grid (pricing tiers) — **THE CONVERSION SECTION**

- Background white, 96px vertical padding, anchor `#programs`.
- Eyebrow: "PROGRAMS"
- H2: "Choose the training that fits your player"
- Intro: "Transparent pricing. No long-term contracts. Every session led personally by a licensed coach."
- 3-column card grid:
  1. **Left card — Technical Weekend Mornings** ($45/session) — ghost style, white bg, 1px grey border.
  2. **Center card — 1-on-1 Private Sessions** ($85/hr) — **featured card**: navy gradient background, white text, "Most Popular" teal badge in top-right, teal accent CTA. Price in teal. This card visually anchors the grid.
  3. **Right card — Summer Camps & PA Days** (from $65/day) — white, ghost style.
- Each card contains: program tag (small uppercase blue label), H3 name, big price (38px), 5-bullet feature list with blue circular checkmarks, full-width CTA button at bottom.
- **All prices** are placeholders — replace with your real rates.

### Section 5 — Why choose us

- Background navy darker `#132735`, 96px vertical padding, white text.
- 4-column grid of value props. Each: icon in gradient blue→navy square (52x52, rounded 12px), H3, 1-paragraph body.
- Values: CPSL-pro background · Nationally licensed · Individual plans · Local pathway focus

### Section 6 — Coach spotlight

- Background white, 96px vertical padding.
- Eyebrow "MEET YOUR COACHES" / H2 "Two former pros. One development pathway."
- 2-column grid of coach cards. Each: left column 220px photo, right column bio + credentials list with teal star bullets.
- Link "See full coach bios →" to `/coaches`

### Section 7 — How it works

- Background `#F8F9FA`, 3-column "steps" grid.
- Each step has a large watermark number in top-right corner (80px, blue at 10% opacity).
- Steps: 1. Free assessment call · 2. Build the plan · 3. Train & progress.
- Below the grid, centered CTA button "Book a Free Assessment" (primary blue).

### Section 8 — Testimonials

- Background white.
- 3-column grid of testimonial cards. Each: 4px teal top border, 5 stars, italicized quote, avatar circle + name + location/age beneath.
- **Replace prototype placeholder quotes with real parent testimonials.** Collect 6–8 over the next month; show 3 on homepage, full set on a dedicated page if you expand.

### Section 9 — FAQ

- Background `#F8F9FA`.
- Max-width 820px centered.
- Accordion-style FAQ. Use Wix's built-in FAQ widget. Style: white cards, 1px border, hover shadow, +/- toggle in a round button (grey when closed, blue when open).
- Include 6 questions (see prototype for full text): age groups · locations · trial session · results timeline · OPDL/showcase · cancellation policy.

### Section 10 — Final CTA band

- Full-width section, gradient background `#116DFF` → `#2B5672`, 80px vertical padding.
- H2 white: "Ready to get your player in form?"
- Subhead: "Book a free 15-minute assessment call, or jump straight into your first session."
- Two CTAs: Accent "Book a Free Assessment" + Ghost white "Book a Session Directly."

---

## 4. Programs page (`/programs`)

### Page hero

- Navy gradient background, 80px padding.
- Breadcrumbs (small): Home / Programs
- H1: "Programs & Pricing"
- Lede: "From first-touch fundamentals to OPDL tryout prep — four training formats built around your player's age, goals, and schedule."

### Primary program grid (3 cards, featured in center)

Same design as homepage section 4, but with more detailed feature lists and anchored IDs for deep linking:
- `#private` → 1-on-1 Private Sessions (featured)
- `#technical` → Technical Weekend Mornings
- `#camps` → Summer Camp 2026

### Secondary program grid (3 more cards)

Below the primary grid, second row of 3 cards:
- `#pa-days` → PA Day Camps ($75/day)
- OPDL Tryout Prep Package ($650 / 8-week block)
- Team / Club Sessions (custom pricing → "Request a Quote")

### "What's included" section

Light grey background. 4-icon value grid: A licensed coach · A written plan · Progress tracking · No long contracts.

### Final CTA band

Same as homepage.

---

## 5. Coaches page (`/coaches`)

### Page hero

Same style as Programs page. H1 "Meet Your Coaches" / lede about 25+ combined years + CPSL + licenses.

### Coach 1 (Eugene Ishchak) — "Split" section

- Left column (55%): Photo of Eugene (square 5:4 aspect ratio, rounded 16px corners).
- Right column (45%): Eyebrow "LEAD COACH" · H2 "Eugene Ishchak" · blue subtitle "TECHNICAL DEVELOPMENT" · 3 paragraphs of bio · teal-star credential list.

### Divider micro-section

Grey background, 56px padding. Centered H2: "Licensed. Experienced. Still playing."

### Coach 2 (Andrei Gapanenko) — Mirrored split

- Left column: bio (55%). Right column: photo (45%). Mirror of Coach 1.

### Philosophy section

Dark navy background. 4-column value grid: Small numbers, real attention · Teach the why · Track progress honestly · Long-term partners.

### Final CTA band

Same gradient as homepage.

---

## 6. Contact page (`/contact`)

### Page hero

Navy gradient. H1 "Book a Free Assessment" / lede about 15 minutes, zero pressure.

### Main split layout

**Left column (55%)** — White card with shadow, contains the contact form:

- Two-column form grid: Parent's name · Player's name · Player age group (dropdown) · City (dropdown) · Email · Phone · Program of interest (dropdown) · How did you hear about us (dropdown) · Notes textarea (full-width).
- Submit button: Primary blue, full-width, "Request My Free Assessment".
- **Wire it:** Use Wix Forms (Business plan) or Wix Forms + Automations to email `info@informsoccer.ca` when someone submits, plus confirmation auto-reply to the parent.

**Right column (45%)** — three stacked info blocks:

1. "Prefer to book a session right now?" — grey box, accent-teal "Book a Session Directly" button → Wix Bookings.
2. "Direct contact" — white card with border. Phone, email, service area.
3. "What happens next?" — navy card, white numbered list explaining the 4 steps.

### Service area "map" section

Light grey background. Embed Google Map centered on Vaughan + service area. (Wix → Add → Google Maps widget.)

---

## 7. SEO settings (set these in each page's SEO panel in Wix)

### Homepage

- **Title:** `Private Soccer Training for Youth (U6–U18) | Vaughan & GTA | In Form Soccer`
- **Meta description:** `Private & small-group youth soccer training in Vaughan, Markham & Richmond Hill. Coached by former CPSL professionals with National & Provincial licenses. 1-on-1, camps & clinics for U6–U18. Book today.`
- **URL slug:** `/`
- **Open Graph image:** Upload a 1200x630 image showing coaching in action.

### Programs page

- **Title:** `Soccer Training Programs & Pricing | In Form Soccer | Vaughan & GTA`
- **Meta description:** `1-on-1 private sessions, small-group technical mornings, summer camps & PA-day camps for youth soccer players in Vaughan, Markham & Richmond Hill. Transparent pricing.`
- **URL slug:** `/programs`

### Coaches page

- **Title:** `Meet the Coaches | In Form Soccer | Vaughan & GTA`
- **Meta description:** `Meet the lead coaches at In Form Soccer — former CPSL athletes with National & Provincial coaching licenses. 25+ combined years coaching youth in the GTA.`
- **URL slug:** `/coaches`

### Contact page

- **Title:** `Contact & Free Assessment | In Form Soccer | Vaughan & GTA`
- **Meta description:** `Book a free 15-minute assessment call with a licensed coach, or book a session directly. Serving Vaughan, Markham & Richmond Hill.`
- **URL slug:** `/contact`

### Schema.org markup (Wix → SEO → Schema Markup)

Add a **SportsActivityLocation** / **LocalBusiness** schema with:
- Name, address (24 Loma Vista Drive, Vaughan, ON L4J 7S5)
- Phone number (add one)
- `areaServed`: Vaughan, Markham, Richmond Hill, Thornhill, Unionville, Toronto
- `sport`: Soccer
- `sameAs`: Instagram / Facebook / YouTube URLs
- `audience`: PeopleAudience, minAge 6, maxAge 18

See the `<script type="application/ld+json">` block in `index.html` for the exact JSON to paste.

---

## 8. Pre-launch checklist

Before you publish the new site, confirm:

- Logo uploaded (replace all "IF" wordmark placeholders)
- Real phone number added in top bar, footer, schema, and every "EDIT" marker
- Real email address set in contact form routing and footer
- Real prices filled in all 6 program cards (markers labeled `EDIT`)
- At least 5 real parent testimonials replacing placeholder text
- Coach photos uploaded (head-and-shoulders on neutral background, 800px minimum)
- Hero video or high-quality hero still uploaded
- Wix Bookings is linked to every "Book a Session" / "Book Now" button
- Contact form tested end-to-end (you receive the email, the parent gets auto-reply)
- Google Business Profile created and verified — this is a separate task from the website but it's the #1 local-SEO lever
- NAP (Name, Address, Phone) identical on website, GBP, Facebook, Instagram
- Sitemap re-submitted in Google Search Console once new URLs are live
- 301 redirects set from any old URLs to new ones (Wix → SEO → URL Redirects)
- Mobile view tested on phone — every CTA reachable, nothing overlapping

---

## 9. What to ship first if you're short on time

If you can't do all of this in one go, ship in this order — each step is valuable on its own:

1. **Fix the homepage hero + title tag + meta description.** 30 minutes of work, moves the needle most.
2. **Add the coach spotlight section.** This is your biggest untapped trust signal.
3. **Publish the Programs page with transparent pricing.** Removes the single biggest booking friction.
4. **Create Google Business Profile + ask current clients for reviews.** Runs in parallel with website work.
5. **Launch the Contact page + free-assessment form.** Opens a second, lower-friction conversion path.
6. **Add testimonials everywhere.**
7. **Build the Coaches page in full.** Deepens credibility for considered-buyer parents.
