# Conversion Audit: Queen City Heating & Air

**Page audited:** https://charlotteheatingandair.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Call / booking — `BOOK ONLINE` top-bar button, hero `CALL US` (`tel:704-634-4466`), Ninja Forms contact form on `/contact-us/`; email `info@charlotteheatingandair.com`
**Audience:** Charlotte-metro homeowners (AC repair/replacement in summer heat) and commercial HVAC buyers; plumbing appears in the firm name/nav but has no page in this crawl
**Views reviewed:** Desktop [yes — headless-Chrome renders + curl DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl reaches this host reliably, so this pass used curl fetches (12 pages dumped in full), headless-Chrome screenshots (desktop 1440px top-of-fold, mobile 412px top-of-fold), a custom extraction pass (titles/metas/H1–H6 outlines, forms/fields, image alt/dimension/lazy counts, tel/mailto, dollar amounts, inline-CSS checks), and the Impeccable detector on the dumped homepage. The contact form is a Ninja Forms JavaScript app — its rendered fields could not be verified from static markup (see §7 caveat). Hero content rotates (slider): desktop and mobile captures caught different slides, which is itself reported as a finding (§2). No scores invented for anything not rendered or measured.

**Pages reviewed (current site structure — 12 dumped in full):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/repair/` | ✅ visited (DOM) |
| 3 | `/installation/` | ✅ visited (DOM) |
| 4 | `/commercial-services/` | ✅ visited (DOM) |
| 5 | `/special-offers/` | ✅ visited (DOM) |
| 6 | `/contact-us/` | ✅ visited (DOM — form is JS app, fields Not verified rendered) |
| 7 | `/about-us/` | ✅ visited (DOM) |
| 8 | Location pages: `/ballantyne/`, `/myers-park/`, `/pineville-nc/`, `/clover-sc/`, `/lake-wylie-sc/` (5) | ✅ visited (DOM) |
| 9 | `/privacy-policy/` (footer/nav link) | ✅ linked (in nav on About dump) |

*No reviews page, blog, FAQ page, financing page, maintenance-plan page, careers page, heating/AC landing pages, or service-area page exists (all probed 404). "Plumbing Services" and "Residential" appear in the nav but no plumbing/residential page was found in the crawl (destinations **Not verified**). There is no prior December audit for this site; this is a fresh first audit.*

---

## Summary (one page)

**First impression (5-second test):** A dark-blue Charlotte HVAC brand ("CLEAN • HONEST • DEPENDABLE") with a green BOOK ONLINE button — and then a rotating hero that, in both desktop and mobile captures, led with **commercial/industrial** messaging ("Professional Commercial and Industrial HVAC SERVICES") and a `CALL US` button, inside a circular photo portal. A homeowner with a dead AC in August lands on a commercial slider. Scrolling on, the "10 years vs 15 years" experience claim contradicts itself on the same homepage, every content block is duplicated in the DOM (headings appear twice verbatim), and the site contains **zero dollar amounts in 12 pages** — this from a firm whose lead-sheet data claims 4.8★ across 478 Google reviews, a proof asset the site never actually prints as text.

**What is working**

- **BOOK ONLINE is always there:** the green top-bar button renders on desktop and mobile and is the right primary verb for HVAC booking (destination Not verified — see §4).
- **24/7 and free-estimate language is consistent:** "Queen City offers 24/7 repair services" (location pages), "free estimate" in multiple metas, `tel:` links real in header/hero/footer.
- **Real business signals exist:** street address (2209 Graham Park Dr, Charlotte, NC 28273), licence "LC# 32340" in the footer, "started in 2009 by Justin McFalls, a second generation plumber… over 20 years" (About), GA4 analytics live (G-5QKC0V4P9C).
- **Five-star reviews ribbon in the hero render:** a blue "Read our ★★★★★ Reviews" badge floats on the hero photo (desktop capture) — the asset exists visually, just not as readable/printable proof (§5).
- **Service/location structure is present:** Repair, Installation, Commercial, plus 5 location pages (Ballantyne, Myers Park, Pineville, Clover SC, Lake Wylie SC).

**Top 3 issues to fix first**

1. **The homepage has no H1 — and its hero slider leads with commercial messaging to residential visitors.** Evidence: dumped homepage H1 count = 0 (only H2s "CALL US TODAY!" ×2); desktop render's hero headline reads "Professional Commercial and Industrial HVAC SERVICES" with a `CALL US` pill; mobile capture likewise shows the slider stage, not a residential promise. Why it matters: the highest-volume audience (homeowners, largely emergency AC) gets no headline, no H1 topic signal, and a commercial first impression. (Severity: Critical.)
2. **Zero prices and a one-item "Special Offers" page.** Evidence: 0 dollar amounts across 12 dumps; `/special-offers/` contains a single repeated offer — "Lifetime warranty on thermostats that our purchased and installed by Queen City" (typo verbatim, repeated ×3 in the DOM). No tune-up coupon, no diagnostic offer, no financing page (probed 404), no maintenance-plan pricing anywhere. Why it matters: HVAC buyers compare on price-shape and offers; this firm hides both while a competitor's coupon card converts them. (Severity: Critical/High.)
3. **The only form lives behind JavaScript on one page — and the page's own text admits it.** Evidence: `/contact-us/` renders a Ninja Forms app; dumped text literally reads "Notice: JavaScript is required for this content." All other 11 pages have **0 forms**. Captures caught the `BOOK ONLINE` button but its destination/behaviour is Not verified from static evidence. Why it matters: if the JS form fails (or a visitor lands on any page but Contact), the "book online" promise has no working surface. (Severity: High.)

**Quick wins (can be done this week)**

- Add a real homepage H1 ("AC repair & replacement in Charlotte — 24/7, free estimates") and lead the hero with residential; move commercial to its own slide/link, not the opening frame.
- Fix the contradictory experience claims (homepage carries both "over 10 years experience" and "over 15 years experience" in duplicate blocks) — pick the true one (About says founded 2009 → 17 years by 2026, owner to confirm) and use it once.
- Give Special Offers real offers: e.g. "$59 tune-up" / "free second opinion" — **only if true** — and fix "that our purchased" → "that are purchased."
- De-duplicate the responsive content blocks (every heading/paragraph ships twice in the DOM — AT users hear everything twice); one H1 per page.
- Print the rating the firm has earned ("4.8★ · 478 Google reviews" — verify current count) as text beside the hero reviews ribbon, linking to the Google profile.

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 4/10 |
| CTAs | 3/10 |
| Trust | 4/10 |
| Pricing | 1/10 |
| Forms | 2/10 |
| Mobile | 4/10 |
| Accessibility | 3/10 |

**Overall: 3.2/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Pricing 1/10 is earned by the zero-dollar-amount count; Forms 2/10 by the JS-gated single-page form. Mobile at 4/10 is a genuine improvement over [7]/[8] — the 412px render is legible and branded — held back by the slider-first-screen problem that affects both viewports.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Queen City at **Performance 28/100, LCP 14.1 s, page weight 4 224 KB**. Corroborating fresh evidence: ~20–24 scripts and 2–3 stylesheets per page, 18–26 KB inline CSS, and **zero lazy-loaded images on every page** (homepage: 31 images, 0 lazy, 7 missing alt). Treat 28/14.1 s/4.2 MB as a snapshot to re-verify with a fresh run before quoting — the structural causes (slider hero, eager images, WPBakery/dt-the7 stack) are visible in today's DOM.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero (desktop + mobile renders, DOM), title/meta sets for 12 pages, About story block, location/service-page intros.

**What is working**

- The brand line is ownable if used: logo lockup reads "QUEEN CITY HEATING, AIR & PLUMBING — CLEAN • HONEST • DEPENDABLE" (mobile render).
- About carries a real founder story: "started in 2009 by Justin McFalls a second generation plumber that had been in the industry for over 20 years."
- Title tag leads with the money keyword honestly: "Charlotte AC Repair | Replacement | Queen City Heating & Air."

**Findings**

- **No homepage H1; topic signal delegated to rotating slides** (Severity: Critical). Evidence: §Summary #1. Why it matters: search/AT get no page topic; humans get a lottery — whichever slide is showing (desktop capture: commercial/industrial).
- **Residential vs commercial vs plumbing identity is muddled** (Severity: High). Evidence: firm name includes Plumbing; nav includes "Plumbing Services" and "Residential" with no pages found in crawl; hero slide 1 is commercial/industrial; homepage copy alternates residential ("your home") and commercial ("home & office") paragraphs. Why it matters: a homeowner can't tell if plumbing is offered, found, or a leftover; a commercial buyer meets personal-brand AC copy. The swap test fails: "clean, honest, dependable" + service lists could be any Charlotte HVAC shop — the 478-review asset and 24/7 claim are the differentiators and neither leads.
- **Experience claims contradict each other on one page** (Severity: High). Evidence: homepage duplicate blocks read "With over 10 years experience…" and "With over 15 years experience…" (both in dumped homepage text); About says founded 2009 (17 years in 2026, owner to confirm) by a man with "over 20 years" in the industry. Why it matters: three different numbers for the same company on the same site — credibility arithmetic a careful buyer notices.

**Recommended fix:** One H1 with audience + service + metro + availability; experience number verified once and used everywhere (distinguish founder's 20+ years in trade from firm's since-2009); decide plumbing's status (page or remove from name/nav copy); title/meta de-duplicated (see §9 for duplicated H1s on inner pages).
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (render + DOM), slider behavior across captures, service/location/contact paths.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Top bar — BOOK ONLINE (green) | Keep (verify destination) | Right verb, persistent; target/behaviour Not verified |
| 2 | Header nav (Home, About, Services, Special Offers, Contact, Plumbing) | Fix | Plumbing/Residential entries have no pages in crawl |
| 3 | Hero slider (commercial slide captured; CALL US pill; circular photo; reviews ribbon) | Fix | Rotating first impression; residential promise not guaranteed first |
| 4 | "From Repairs and Maintenance, to a New System — Queen City Heating, Air & Plumbing does it all" (REPAIRS / MAINTENANCE / NEW UNIT INSTALLATION) | Keep, fix claim | Right structure; experience numbers contradict (§1) |
| 5 | Energy-efficient/environmentally-friendly blocks (duplicated verbatim ×2 in DOM) | Fix | Duplication wastes the slot; "lowest cost" claim with zero prices (§6) |
| 6 | Areas served (Charlotte, Ballantyne, Myers Park, Pineville, Clover, Lake Wylie) | Keep | Coverage exists — but location pages are word-for-word clones (§3) |
| 7 | Footer (address, LC# 32340, email, hours absent) | Fix | Licence present ✓; no hours, no rating, no service list |

**Findings**

- **First-screen roulette** (Severity: High). Evidence: desktop capture = commercial/industrial slide; mobile capture = slider stage with logo/arrow framing (headline below the fold in the capture). Why it matters: the homepage's job — instant audience + offer + action — is delegated to a carousel timer.
- **Conversion requires leaving the page** (Severity: High). Evidence: homepage forms = 0; the only form is the JS Ninja Form on `/contact-us/`; hero CTA is `CALL US` (phone). Why it matters: after-hours/text-preferring buyers hit a dead end on 11 of 12 pages (§7).
- **Location pages are clones** (Severity: Medium). Evidence: Ballantyne/Clover/Lake Wylie/Myers Park/Pineville dumps share identical body paragraphs ("If your HVAC unit has reached the end…") differing only in the place name. Why it matters: five thin clone pages dilute rather than localize; one real service-area page with per-area proof beats five spun ones.

**Recommended fix:** Static residential-first hero (H1 + BOOK ONLINE/call pair + rating line); commercial gets its linked slide/section, not the opening frame; one server-rendered form band on homepage + repair pages; consolidate location pages into one area page (or differentiate each with a photo + local proof line).
**Impact / Effort:** High / Medium.

### 3. Copy (4/10)

**What I checked:** Homepage blocks, service pages, location pages, Special Offers, About, metas/titles.

**What is working**

- Service intros speak symptom-first: "Is your air conditioner making strange noises that are keeping you up at night? Is a smell emanating…" (Repair page) — a homeowner recognizes their problem.
- Practical lifespan guidance: "…somewhere between 10-15 years… then sign up for AC maintenance" (Repair) — honest framing, though no plan is actually sold (§6).
- "ALL MAJOR BRANDS" heading on Repair signals brand-agnostic service.

**Findings**

- **Everything is duplicated** (Severity: High). Evidence: homepage blocks, service headings, paragraphs, and offers repeat verbatim ×2–3 in dumps (responsive-duplication pattern: identical "Energy -Efficient…" block twice; "Lifetime warranty…" offer ×3; H3 paragraphs ×2 on location pages). Why it matters: screen readers and text browsers hear the page twice; users sense padding; any contradiction (10 vs 15 years, §1) gets printed twice.
- **Offer copy has a grammar break in the headline offer** (Severity: Medium). Evidence: "Lifetime warranty on thermostats that our purchased and installed by Queen City." Why it matters: the single offer on the offers page is ungrammatical — the firm selling precision installs looks careless at the exact moment it promises a lifetime warranty.
- **Meta/title debris** (Severity: Medium). Evidence: commercial-services meta reads "The best and most reliable commercial HVA C repair…" ("HVA C" typo for HVAC); service titles are ALL-CAPS fragments ("REPAIR," "INSTALLATION," "COMMERCIAL HVAC SERVICES"). Why it matters: search snippets carry the typo to the click decision.

**Recommended fix:** De-duplicate responsive blocks (one markup path, CSS hides/shows — not copy-paste twins); fix "that our purchased" and "HVA C"; one experience number, one voice, everywhere.
**Impact / Effort:** Medium / Low–Medium.

### 4. CTAs (3/10)

**What I checked:** Every CTA on homepage renders + header/footer, service pages, contact page (text, type, destination where verifiable).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | BOOK ONLINE | Top bar, every page | Green button | Destination/behaviour **Not verified** (no form href found in curl DOM extracts for this label) | Keep verb; point to real scheduler/form |
| 2 | CALL US | Hero pill (blue) | `tel:` button (704-634-4466) | Call-only hero; no booking path in first screen | Primary: "Book online" + secondary "Call (704) 634-4466" |
| 3 | See More | Hero/slider area | Text-link button | Read-more where a quote verb belongs | "Get a free quote" → contact |
| 4 | COMMERCIAL SERVICES | Homepage block | Button/link | Fine, but leads the homepage over residential (§2) | Keep as section link after residential hero |
| 5 | (JS form submit) | `/contact-us/` Ninja Form | Submit (rendered label Not verified) | Form is JS-only; no reply-time microcopy verifiable | "Book my service call" + "We reply within one business day" (only if true) |
| 6 | 704-634-4466 ("CALL US TODAY!") | Location pages H2 | Heading-as-CTA | Phone as heading, not linked button in extracts (tel: present site-wide ✓) | Link it; keep H2 as text |
| 7 | info@charlotteheatingandair.com | Header/footer | `mailto:` | Real ✓ | Keep |

**Findings**

- **The best verb (BOOK ONLINE) is the least verifiable element on the site** (Severity: High). Evidence: button renders prominently on both captures; extraction found tel:/mailto: links but no verifiable booking destination for this label. Why it matters: the firm's #1 CTA may be a dead anchor — the single most important thing to test in a real browser before any pitch.
- **Hero action = phone only** (Severity: Medium). Evidence: §Summary #3. HVAC emergencies do favor calls — but "book online" is the firm's own top-bar promise; the hero should carry both.
- **No urgency/offer CTAs** (Severity: Medium). Evidence: no tune-up offers, no "sign up for maintenance" button despite maintenance copy (§3), no financing CTA (no financing page). Why it matters: the recurring-revenue actions (maintenance plans) are described, never sold.

**Recommended fix:** Verify/fix BOOK ONLINE to a working scheduler or server-rendered form; hero CTA pair (Book + Call); maintenance-plan CTA band ("Join the Comfort Club — from $X/mo," only if a real plan exists); one submit verb with expectation microcopy.
**Impact / Effort:** High / Low–Medium.

### 5. Trust (4/10)

**What I checked:** Reviews ribbon (render), testimonials/rating text search across 12 dumps, About founder story, footer licence, brand/award mentions, address/hours.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| "Read our ★★★★★ Reviews" ribbon | Rating badge (visual) | Hero photo (desktop render) | Medium — visible proof cue; **no readable rating text, count, or destination verified**; `/reviews/` 404s |
| Licence "LC# 32340" | Credential (numbered) | Footer (all pages in extracts) | Medium-strong — specific number, checkable |
| Founded 2009; founder Justin McFalls, 2nd-generation plumber, 20+ yrs in trade | Longevity/story | About page | Medium-strong — human, specific |
| 24/7 repair availability | Capacity promise | Location/service pages | Medium — repeated claim, no corroborating detail (e.g. no after-hours note) |
| Address 2209 Graham Park Dr + email + phone | Business reality | Footer/header | Medium ✓ |
| Google aggregate 4.8★ / 478 reviews (lead-sheet data) | Rating | **Not printed as text anywhere in 12 dumps** | Absent on-page — the firm's biggest trust asset is invisible to text/AT/search |
| Named testimonials / case studies / photos of work | Social + work proof | **None found in extracts** | Absent |
| BBB / carrier-dealer badges (Carrier/Trane/Lennox) | Accreditation | **None found** in keyword extracts | Absent (contrast [8]'s GAF/BBB page) |
| "Lifetime warranty on thermostats…" | Warranty claim | Special Offers (only offer) | Weak — unverifiable scope, typo'd headline (§3) |
| Experience "10 years" vs "15 years" | Hygiene (negative) | Homepage duplicate blocks | Actively undermines (§1) |

**Findings**

- **478-review firm presenting like a first-year shop** (Severity: High). Evidence: table above. Why it matters: if the lead-sheet count is even approximately current (verify before publishing), this is the strongest local proof in the batch — and the site reduces it to a ribbon graphic with no number, no quotes, and a 404 reviews path.
- **Founder story is buried on About with no form anywhere near it** (Severity: Medium). Evidence: About forms = 0; story text is an H3 paragraph duplicated ×2. Why it matters: the human proof ("second generation plumber") should sit beside the booking action, once, as an H2.
- **Contradictory numbers read as carelessness** (Severity: Medium). Evidence: §1 (10 vs 15 years). Why it matters: trust arithmetic is the buyer's first filter.

**Recommended fix:** Verified aggregate line ("4.8★ · 478 Google reviews") as text in hero + above form; 3 named testimonials on homepage/repair; founder line (2009, McFalls) in the trust strip; one experience number everywhere.
**Impact / Effort:** High / Low.

### 6. Pricing (1/10)

**What I checked:** All 12 dumps for dollar amounts, offers, financing/maintenance price-shape.

**Findings**

- **Zero dollar amounts site-wide** (Severity: Critical). Evidence: extraction across 12 dumps returned `dollar amounts: []`. No diagnostic fee, no tune-up price, no install range, no financing APR/terms, no maintenance-plan price — despite "lowest cost for you, the homeowner" (homepage) and "without costing an arm and a leg" claims. Why it matters: identical December-pattern leak: unpriced claims of affordability ask the buyer to trust a number they can't see; HVAC shortlists are routinely decided on exactly these figures.
- **Special Offers page offers one thermostat warranty** (Severity: High). Evidence: §Summary #2. No "$X off," no seasonal tune-up, no second-opinion offer. Why it matters: the offers page exists (nav position!) and spends it on the weakest possible offer, typo'd.
- **Maintenance is preached, never priced or sold** (Severity: Medium). Evidence: "sign up for AC maintenance with our team today!" (Repair) — but no maintenance page (404), no plan name, no price, no enroll CTA in extracts. Why it matters: recurring plans are the industry's LTV engine; the site describes the sermon and omits the collection plate.

**Recommended fix:** Price-shape lines per service (diagnostic fee, tune-up special, install "from $X" ranges — owner-confirmed only); a real offers row (3 offers max, each with terms line); maintenance plan card with price if a plan exists, or remove the sermon copy.
**Impact / Effort:** Critical / Medium (owner numbers required).

### 7. Forms (2/10)

**What I checked:** `/contact-us/` Ninja Forms markup, form presence on all 12 pages, labels/required/autocomplete in static DOM, tel/mailto fallbacks.

**Field audit:**

| Surface | Presence | Evidence |
|---|---|---|
| Homepage | **0 forms** | Extract: forms=0 |
| Repair / Installation / Commercial / About / locations / offers | **0 forms** (all) | Extract per page: forms=0 |
| `/contact-us/` | 1 Ninja Forms app | Field names exist only as JS templates (`{{ data.custom_name_attribute… }}`, honeypot `nf-field-hp`); page text: "Notice: JavaScript is required for this content."; labels/required/rendered fields **Not verified** |
| Fallbacks | `tel:704-634-4466` / `tel:7046344466`, `mailto:info@…` | Real links in shared header/footer ✓ |

> Caveat: the contact form is rendered by JavaScript (Ninja Forms). Field counts, labels, required states, and submit text below are from static markup/templates only; the rendered form, its validation, delivery, and confirmation copy are **Not verified** (no test submission sent, fields not opened in a browser this pass). `autocomplete`: none found in static DOM.

**Findings**

- **One door, JS-gated, on the deepest page** (Severity: Critical/High). Evidence: table above. Why it matters: the firm's booking promise (BOOK ONLINE) depends on a JS app two clicks from the homepage — and zero clicks from every service page.
- **Rendered form quality unknown by construction** (Severity: High). Evidence: labels exist only as template literals in curl DOM; whether visible labels, correct `type="tel"`, required markers, or error text render cannot be verified statically. Why it matters: §7's reduced-friction spec can't be checked — first verification step at pitch time is opening this form in a real browser.
- **No expectation microcopy verifiable** (Severity: Medium). Evidence: contact text extract shows "PLEASE COMPLETE This brief contact form with your basic information and request. We will get back with you as quickly as possible." — vague ("as quickly as possible" is not a time), and it's the only reassurance found.

**Reduced-friction version (target spec, to verify against the rendered form):** server-rendered (or JS-enhanced-with-fallback) form on homepage + repair + installation + contact: Name, Mobile phone (`type="tel"`, required), Email (required), Service needed (select: Repair / Install / Maintenance / Commercial), Message (optional); visible labels, `autocomplete="name|tel|email"`, honeypot retained, microcopy above submit: "Free estimates · 24/7 emergency line (704) 634-4466 · We reply within one business day" (only if true), submit: "Book my service call." Test delivery + confirmation state end-to-end.
**Impact / Effort:** Critical / Medium.

### 8. Mobile (4/10)

**What I checked:** 412px headless homepage render vs desktop render; DOM image/script counts across 12 pages.

**What is working**

- Mobile header renders legibly: BOOK ONLINE button, logo lockup with tagline, slider stage — no text clipping observed in the capture (unlike [7]'s overflow).
- `tel:` and `mailto:` are real links; skip link present; zoom allowed; GA4 live.
- Desktop hero is composed (circular photo portal, reviews ribbon) — the brand system renders as designed on desktop.

**Findings**

- **Slider-first-screen on mobile buries the headline/action** (Severity: High). Evidence: mobile capture shows the slider stage (logo, arrow, circular photo) with the "From Repairs and Maintenance…" heading only at the bottom edge — the H1-equivalent promise and CTA pair are not in the first mobile screen. Why it matters: phone visitors (the emergency majority) must scroll/swipe past a carousel gamble to find what the firm does and the BOOK ONLINE path.
- **Zero lazy-loading + heavy snapshot** (Severity: Medium). Evidence: lazy = 0 on all 12 dumps (homepage 31 imgs eager); §Summary snapshot (Perf 28, LCP 14.1 s, 4 224 KB) vs ~20–24 scripts/page. Why it matters: every image competes for the first paint on a throttled phone connection.
- **Reviews ribbon cropped at the hero's right edge in desktop capture** (Severity: Low). Evidence: desktop render description — ribbon floats at the far right edge beside the circular photo. Why it matters: a partially cropped badge reads as sloppiness; on mobile its placement is Not verified from the capture.

**Recommended fix:** Static mobile hero (H1 + CTA pair + rating line, photo below or side); sticky bottom [Call] [Book online] bar; lazy-load below-fold images; re-measure LCP after slider removal from the critical path.
**Impact / Effort:** High / Medium.

### 9. Accessibility (3/10)

**What I checked:** Heading order (DOM + detector), image alt/dimension/lazy counts, skip link, viewport, inline-CSS focus/motion/tracking, contrast (detector).

**What is working**

- Skip-to-content present on all dumps; viewport zoom allowed; inner pages have 0 missing alts (homepage has 7 of 31 missing — see below); GA4 present (G-5QKC0V4P9C, appears twice in dumps — verify single tagging).

**Findings**

- **Duplicate H1s on nearly every page; none on the homepage** (Severity: High). Evidence: homepage H1 = 0; Ballantyne/Clover/Myers Park/Pineville/Lake Wylie H1 ×2 each (identical); Repair H1 ×3 ("REPAIR," "QUEEN CITY" ×2); Installation/Commercial/Special Offers/About similarly ×2–5, with whole blocks duplicated (see §3). Why it matters: AT users hear doubled pages; outline-based extraction gets noise; the homepage — the page that needs the signal most — has none.
- **Cyan accent text fails contrast (detector-measured)** (Severity: Medium). Evidence: `#00ccff` on `#ffffff` = **1.9:1** (need 3:1 large / 4.5:1 body), flagged at multiple locations; advisory `#7c7c7c` on white = 4.2:1 (need 4.5:1); plus cramped-padding on a text column. Why it matters: the bright-sky accent is used for visible text/links — unreadable for many low-vision readers.
- **Homepage image hygiene lags inner pages** (Severity: Medium). Evidence: home 31 imgs, 7 missing alt, 3 missing width/height, 0 lazy; inner pages 0 alt-miss but also 0 lazy everywhere. Why it matters: the landing page is the worst-exposed page.
- **No focus/motion rules in inline CSS; `transition: all` present** (Severity: Low). Evidence: inline CSS 18–26 KB/page; `:focus-visible` absent, `prefers-reduced-motion` absent, `transition: all` ×1 per page. Linked dt-the7 CSS behaviour **Not verified**.

**Recommended fix:** One H1 per page (promise-first on home); de-duplicated markup (CSS responsive swaps, not twin blocks); darken cyan accent to ≥4.5:1 for text use (detector re-run); alt-text pass on homepage images; lazy below fold; `:focus-visible` + reduced-motion spec'd.
**Impact / Effort:** High / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: homepage H1 + residential-first static hero; one experience number everywhere; aggregate rating line (verify) in hero + above form; Special Offers real offers + typo fix; BOOK ONLINE destination verified/fixed; "HVA C" meta fix | Major projects: unified server-rendered booking form (home + service pages); maintenance-plan page with price-shape; sticky mobile [Call] [Book]; slider off critical path + lazy images + fresh Lighthouse |
| **Low impact** | Fill-ins: plumbing nav decision (page or remove); location-page consolidation; licence LC# into hero trust strip; GA duplicate-tag check | Later: blog/SEO content (none exists); commercial landing depth; financing page (only if financing is truly offered) |

### Ordered action list

1. Homepage H1 + static residential-first hero (commercial demoted to its own section/link) | Positioning/Flow | Critical | High impact / Low effort | First screen guarantees audience, offer, action on every visit/device
2. Verify BOOK ONLINE end-to-end; server-rendered booking form on homepage + repair + installation (tel-typed, autocomplete, reply-time microcopy, "Book my service call"); test delivery | Forms/CTAs | Critical | High impact / Medium effort | The #1 CTA actually books, from any landing page
3. Pricing surface: owner-confirmed price-shape lines (diagnostic/tune-up/install ranges), real offers row on Special Offers, maintenance plan card with price (if a plan exists) | Pricing | Critical | High impact / Medium effort | Buyers can shortlist; offers page stops overselling a thermostat line
4. Print the proof: verified aggregate rating line (hero + form), 3 named testimonials, founder/2009 line + LC# 32340 into one trust strip; fix 10-vs-15-years contradiction | Trust | High | High impact / Low effort | 478-review asset becomes visible credibility
5. De-duplicate markup + one H1/page; fix "that our purchased," "HVA C," ALL-CAPS fragment titles | Accessibility/Copy | High | Medium impact / Low–Medium effort | AT/search get one clean page; typos stop taxing trust
6. Mobile pass: CTA pair above fold 412px, sticky bottom [Call] [Book online], lazy below-fold images, slider removed from first paint | Mobile | High | High impact / Medium effort | Phone-first emergency buyers act in screen one
7. Contrast pass: cyan accent darkened to ≥4.5:1 for text (detector-verified), grey body text lifted if used for content | Accessibility | Medium | Medium impact / Low effort | Brand accent becomes readable |
8. Footprint/eidentity decision: plumbing page or nav removal; reviews ribbon linked to real reviews surface (Google profile or new /reviews/) | Positioning/Trust | Medium | Medium impact / Low effort | Name/nav promise matches serviced reality |
9. Location consolidation: one service-area page with per-area proof lines/photos instead of five clones (or differentiate each) | Flow/Copy | Medium | Medium impact / Low effort | Coverage page actually localizes |
10. Rebuild pitch: lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP targets verified fresh; static hero, scope-first service pages, printed rating, real offers, unified form, sticky mobile bar | Mobile/Speed | High | High impact / High effort | Structural fix for slider/LCP/duplication debt |

---

## Recommended tests

1. **Hero:** If the homepage leads with a static residential H1 + BOOK ONLINE/call pair (instead of a rotating commercial slide), then first-screen bookings/calls will increase, because homeowners will no longer need to wait for the right slide.
2. **Forms:** If a server-rendered form appears on homepage + repair pages and BOOK ONLINE is verified working, then online bookings will increase, because the action stops depending on a JS app on the deepest page.
3. **Pricing:** If tune-up/diagnostic/install price-shape lines and a real offers row publish (owner-confirmed), then estimate requests will increase, because Charlotte buyers can shortlist without a quote call.
4. **Trust:** If the verified rating line (4.8★/478 — verify) and founder/licence strip sit above the form, then form starts will increase, because the proof finally appears at the decision point.

*(Low-traffic note: single-metro firm — treat as prioritized recommendations; compare before/after over 60 days of form submissions and call-tagged calls. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop top-of-fold + mobile 412px top-of-fold) + curl DOM dumps for 12 pages + Impeccable detector on the dumped homepage + inline-CSS checks. Detector findings (measured on dumped styles): low-contrast `#00ccff` on white 1.9:1 (multiple), advisory `#7c7c7c` 4.2:1, cramped-padding ×1; no flat-hierarchy/heading-skip flags on the homepage dump (outline problems were counted directly in DOM — see D3). Brand facts from renders: dark navy/black gradient header, sky-cyan accents, bright-green BOOK ONLINE button, circular photo-portal hero, skyline silhouette, ribbon logo ("CLEAN • HONEST • DEPENDABLE"), ALL-CAPS section headings, reviews ribbon badge at hero edge.

**What is working (design):** the brand identity is coherent and recognizably local (skyline + ribbon lockup, blue system, green action button) — and unlike [8], the hero actually renders in captures on both viewports. The circular photo portal is distinctive. Keep the skyline/ribbon identity, the dark-blue system, and the green booking verb; fix the slider-first impression, duplication, and contrast.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Hero is a rotating slider whose opening frame is commercial** (renders: "Professional Commercial and Industrial HVAC SERVICES" + CALL US pill) | First impressions are a lottery (§2): the majority audience (residential) may never see itself addressed; slider chrome (arrows, portal) consumes the persuasion budget | Static hero: residential H1 + audience subheads + CTA pair + rating line; commercial/photography carousel (if kept) demoted below the fold |
| D2 | **Circular photo portal + edge ribbon is decoration spending the hero's budget** (desktop render: condenser-unit circle, "Read our ★★★★★ Reviews" ribbon at the far-right edge, half-cropped feel) | Gimmick geometry competes with the headline/CTA; the one proof badge sits at the crop line instead of composing the trust strip | Photography rectangle/crop that serves the message (crew/tech at a unit, face visible); rating moves into a composed trust row under the CTAs |
| D3 | **DOM duplication as a design system** (extracts: duplicate H1s ×2–5, twin blocks verbatim, offers ×3) | One responsive design implemented as two documents — AT hears doubles, editors must maintain twins (hence 10-vs-15-years drift, §1) | One markup path; responsive behavior in CSS; acceptance = view-source shows each sentence once |
| D4 | **ALL-CAPS shouting hierarchy** (renders/DOM: "REPAIR," "INSTALLATION," "SPECIAL OFFER," "CALL US TODAY!") | Template-preset voice: everything at maximum volume reads as volume, not importance; scannability suffers (§9 flat-hierarchy cousin) | Sentence-case display with a stepped scale (≥1.25); reserve caps for the phone number/urgency line only |
| D5 | **Cyan accent fails on white** (detector: `#00ccff` 1.9:1 multiple) | The brand's bright accent is used where text/accents must read — illegible to many (§9) | Deepen cyan one-two steps for text uses (≥4.5:1 body / ≥3:1 large, detector-verified); keep bright cyan for large graphic fills only |
| D6 | **Two competing primaries** (green BOOK ONLINE top-bar vs blue CALL US hero pill) | No single door: the eye must choose between book/call before understanding the offer (§4) | Hierarchy: [Book online] filled green primary + [Call (704) 634-4466] text-secondary with icon, consistent in hero and sticky bar |
| D7 | **Mobile first screen is a stage, not a message** (412px render: slider framing dominates; headline at bottom edge) | Phone-first buyers scroll past staging to find the promise (§8) | Mobile hero = H1, one-line proof, CTA pair, then photo; slider (if any) below |
| D8 | **Inner pages are heading fragments** (DOM: "REPAIR," "INSTALLATION," "COMMERCIAL HVAC SERVICES" as H1s, duplicated) | Page-type mismatch: banners instead of buying surfaces; scope/price/FAQ structure absent (§§2–3) | Service template: promise H1 → symptoms/scope → process → price-shape/offers → form; location pages consolidated with real local proof |
| D9 | **Interface-quality debt is duplication + weight, not chaos** (DOM/detector/Vercel checks: ~20–24 scripts, 0 lazy images, `transition: all` ×1, no `:focus-visible`/reduced-motion in inline CSS, 7 homepage alt misses) | The stack (dt-the7/WPBakery) duplicates content and ships every image eagerly — LCP snapshot §8 | Rebuild spec: single-markup templates, sized/priority hero media, lazy below fold, visible focus, reduced-motion, one H1/page, current versions, metadata stripped; detector re-run post-build |

### Redesign Direction

**Concept: "Charlotte keeps its cool"** — Queen City sells relief: AC fixed today, crew at the door, price known upfront. The redesign leads with that relief (residential, photographic, one green booking verb) and lets the skyline/ribbon identity carry local trust. Explicitly **not** a coupon-blast lead-gen template, not a dark commercial-only industrial look, not a slider showroom.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep navy/skyline/ribbon + green booking verb; calmer bands, sentence-case display, photography that shows people/units/homes. Direction B (client's choice): bolder "relief-first" variant — full-bleed home/crew photography, rating + 24/7 in the hero subhead, offers card pinned in hero |
| Typography | Display sans with stepped scale (≥1.25), sentence case; tabular numerals for phone/hours/licence/rating; caps reserved for the phone line |
| Layout | Left-aligned bands: Header (BOOK ONLINE) → Hero static (H1: Charlotte AC repair/replacement + 24/7, CTA pair, trust row: rating/licence/founded-2009) → Services (Repair/Install/Maintenance cards with price-shape) → Offers (3 real offers) → Reviews (aggregate + 3 named) → Areas (one page) → Contact/form band |
| Colour | Deep navy grounds, white body; green = booking only; cyan deepened to ≥4.5:1 wherever it carries text (detector-verified), bright cyan for graphics only; one accent job each |
| Imagery | Real Charlotte homes/units/crew (cityscape motifs already in brand); captioned jobs (service · neighborhood); hero media sized/priority-loaded, rest lazy |
| UI / components | One kit: [Book online] filled green + tel: secondary (+ sticky mobile [Call] [Book]); service card with price-shape line; offer card with terms; reviews molecule; unified server-rendered form (visible labels, tel/autocomplete); credential strip (LC# 32340 + rating + since-2009 founder line) |
| Hero / sections | H1 pattern: "AC repair & replacement in Charlotte — fixed today, priced upfront" + subhead "24/7 emergency · free estimates · 4.8★ (478 reviews — verify)"; commercial routed via secondary link |
| Brand feeling | "Clean, honest, dependable — and bookable": relief without roulette. Success test: 5 seconds at 412px (JS partially broken) → who/what/where/proof/action all present, listed once |

*Direction fitted to this business (Charlotte residential-first HVAC with commercial arm; existing skyline/ribbon identity, licence LC# 32340, founder story, 24/7 claim); proposed from rendered evidence, not quoted as existing brand guidelines — confirm aggregate rating/count, experience years (firm vs founder), maintenance-plan existence/pricing, price-shape figures, and plumbing's service status with the client before publishing.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1, 3 (offers/price-shape lines), 4, 5, 7, 8 are copy/settings inside the current stack — H1 + hero order, proof strip, typo/de-dup pass (template-level), contrast deepen. Item 2 (form verification + server-rendered band) needs a browser test session but no rebuild. The Criticals (no H1/commercial-first hero, zero prices, JS-gated form) all close without touching dt-the7.

**Then pitch the rebuild:** a slider-led, duplication-by-template site with a JS-only form and zero lazy-loading is structural debt (snapshot LCP 14.1 s / 4.2 MB). Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): two design directions to choose/tweak — (A) evolved-brand modernisation per above (kept skyline identity, static hero, proof/offers molecules), (B) bolder relief-first variant — both on the same fast, conversion-structured skeleton (unified form, printed rating, real offers + maintenance pricing, sticky mobile bar, one-H1 discipline). The logo/brand assets, founder story, licence, reviews content, and location coverage carry straight over; the clone location pages become one real areas page.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (GA4 ID present G-5QKC0V4P9C — counts not verified; ID appearing twice in dumps noted, single-vs-duplicate tagging Not verified), Search Console, fresh Lighthouse/CWV (snapshot from `50-wordpress-leads.xlsx` only — re-run before quoting), BOOK ONLINE destination/behaviour and the Ninja Forms rendered fields/delivery/confirmation (JS app; no browser form test this pass), reviews ribbon destination (`/reviews/` 404s; Google profile link Not verified), plumbing/residential nav destinations, BBB/carrier-dealer status (none found — absence in extracts, not proof of non-membership), competitor comparison, ROI modelling. Slider rotation timing and which slide is default/first-paint in a real browser are Not verified beyond the two captures.
- Evidence notes: 12 pages dumped via curl; counts (H1s, forms, images, dollars) from those dumps and the extraction pass. Duplication findings are from dumped markup (twin blocks verbatim); whether duplication is responsive CSS-hidden twins vs always-visible repeats is Not verified from static DOM — either way AT/SEO exposure stands. Detector contrast ratios computed from the site's own CSS values in the dump, quoted as measured with thresholds.
- Assumptions: primary goal = bookings/calls (no online scheduling verified — BOOK ONLINE destination assumed intended as booking, to verify); lead-sheet figures (4.8★/478 reviews, Perf 28/LCP 14.1 s) are owner-side snapshots to re-verify before publishing; experience years (firm since 2009 from About vs homepage 10/15 claims), maintenance-plan existence, price-shape figures, financing availability, and plumbing service status are the client's to confirm — this report specifies the slots, not the claims. There is no December audit for this site to supersede; findings are first-pass and should be re-verified live (including opening the BOOK ONLINE flow and contact form in a real browser) at pitch time.
