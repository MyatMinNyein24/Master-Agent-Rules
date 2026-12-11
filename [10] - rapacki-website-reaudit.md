# Conversion Audit: Rapacki + Co.

**Page audited:** https://rapacki.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Consultation booking — `SCHEDULE A CONSULTATION` buttons (Firm/What We Do), `LET'S DISCUSS YOUR TAX PLANNING NEEDS` (Case Studies), `Contact Us: 952-945-5011` top bar; email `joe@rapacki.com`; client actions (Make a Payment, Canopy Client Portal, SafeSend Returns) are secondary
**Audience:** Twin Cities individuals, families and small businesses needing tax prep/planning or bookkeeping; existing clients using payment/portal links
**Views reviewed:** Desktop [yes — headless-Chrome renders + curl DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl reaches this host reliably, so this pass used curl fetches (13 URLs fetched, 10 unique pages dumped in full — `/payments` and `/payments/` are the same page), headless-Chrome screenshots (desktop 1440px top-of-fold, mobile 412px top-of-fold), a custom extraction pass (titles/metas/H1–H6 outlines, forms/fields, image alt/dimension/lazy counts, tel/mailto, dollar amounts, inline-CSS checks), and the Impeccable detector on the dumped homepage. The `SCHEDULE A CONSULTATION` buttons' destinations could not be verified from static markup (no matching href found in curl dumps — see §4/§7 caveats). No scores invented for anything not rendered or measured.

**Pages reviewed (current site structure — 10 unique pages dumped in full):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage ("Welcome") | ✅ visited (render + DOM) |
| 2 | `/firm/` | ✅ visited (DOM) |
| 3 | `/what-we-do/` | ✅ visited (DOM) |
| 4 | `/case-studies/` | ✅ visited (DOM) |
| 5 | `/contact/` | ✅ visited (DOM) |
| 6 | `/accounting-firm-client-resources/` | ✅ visited (DOM — note: titled "Employment Opportunities") |
| 7 | `/payments/` | ✅ visited (DOM) |
| 8 | `/safesend-returns/` | ✅ visited (DOM) |
| 9 | `/newsletter/` | ✅ visited (DOM) |
| 10 | `/tax-tips/` | ✅ visited (DOM) |
| 11 | `/tax-video/` | ✅ visited (DOM) |
| 12 | Homepage `#praise` section (testimonials anchor, in-page) | ✅ visited (part of homepage DOM) |

*No intake/consultation form page, pricing page, reviews page, blog, or FAQ page exists in the crawl. There is no prior December audit for this site; this is a fresh first audit.*

---

## Summary (one page)

**First impression (5-second test):** A calm teal "Small Firm. Big Difference." CPA brand over a sunset-over-water hero photo — then the headline is an H2 overlaid in italic white on the photo ("Edina CPA Firm Rapacki + Co. Serving Minneapolis and the Twin Cities"), with **no call to action in the hero at all**. The real H1 ("Edina CPA and Accounting Firm Serving Minneapolis and the Twin Cities") sits below the photo, the desktop nav's loudest links are Make a Payment / Newsletter / Canopy Client Portal (existing-client chores), and on the 412px mobile render the hero line and the H1/body copy run past the right edge and are clipped. Underneath that 2010s-Enfold surface sits the best content proof in this batch — three written case studies with a confidentiality note, named testimonials, a named four-person team with direct emails — none of it connected to a working booking surface: **zero forms on any page**, and the `SCHEDULE A CONSULTATION` buttons' destinations could not be verified from static evidence.

**What is working**

- **Real proof, in writing:** three tax-planning case studies (sole-proprietor→S-corp analysis, high-income couple with restricted stock, rental-property purchase analysis) with "Names and identifying details have been changed… results will vary" — the honest framing buyers of CPA services want.
- **Named testimonials with specifics:** Lisa Eckert (incorporation saved her money), Joan G. ("about 8 years now"), Estanislao Pons Estel (tax notice resolved) — on the homepage Praise section, not hidden.
- **Human firm, since 2000:** founder Joseph L. Rapacki Jr. plus Rita Ertl, Carol Hove, Satwik Eluri named on `/firm/` with direct emails; office at 6800 France Ave. South #120, Edina, MN 55435; even a "Serving Nantucket Island Clients" note shows real-world reach.
- **Clear service menu:** Tax Prep & Planning, Retirement Strategy, Books & Financials, Business Support (homepage) expanded properly on `/what-we-do/` (incl. QuickBooks Setup, IRS Representation, Entity Selection).
- **Client infrastructure exists:** Canopy Client Portal, SafeSend Returns, payments page (pay firm/IRS/state), tax tips/video resources.

**Top 3 issues to fix first**

1. **There is no way to book online.** Evidence: 0 forms / 0 inputs on all 11 dumps; `SCHEDULE A CONSULTATION` (Firm, What We Do) and `LET'S DISCUSS YOUR TAX PLANNING NEEDS` (Case Studies) buttons have no verifiable destination in static markup (grep for consult/schedule/calendar hrefs found none — only Facebook); `/contact/` is address + phone + email cards, "Call or email to discuss…". Why it matters: every conversion path tops out at phone/email — and if those buttons are dead or JS-only elsewhere, the firm's primary verb is decorative. (Severity: Critical.)
2. **Zero prices, zero fee-shape — for a professional-services buyer who is explicitly price-comparing.** Evidence: 0 dollar amounts across 11 dumps. No engagement-letter ranges, no "individual return from $X," no bookkeeping monthly ranges, no free-consultation statement (the word "free" appears only as "stress-free"). Why it matters: CPA shortlists are decided on fee-shape and fit; this site answers neither and leaves the first call as the price-discovery mechanism. (Severity: High.)
3. **Mobile hero/H1 text is clipped at the right edge, and the homepage outline is broken.** Evidence: 412px render — hero overlay line, the H1 and following paragraphs run past the viewport edge ("Edina CPA and Accounti…" cut); DOM: homepage carries **3 H1s** ("Edina CPA and Accounting Firm…", "What We Do", "Praise") while the visible hero headline is an H2 duplicated ×2; detector: flat type hierarchy 1.00:1 and skipped-heading ×2. Why it matters: the first mobile screen fails the 5-second test, and AT/search outlines inherit the mess. (Severity: High.)

**Quick wins (can be done this week)**

- Point `SCHEDULE A CONSULTATION` at a verified scheduler URL or a server-rendered intake form, and add the same form band to homepage + what-we-do + case studies.
- Hero CTA pair: static H1 line with [Schedule a consultation] + tel: secondary; demote Payment/Portal/Newsletter from the top bar to utility size (keep them — clients need them — but below the prospect verb).
- One H1 on the homepage (the "Edina CPA and Accounting Firm…" line), hero line demoted to a strapline; fix the 412px overflow (viewport meta/sizing — diagnose, likely a fixed-width Enfold row).
- Fee-shape lines, owner-confirmed (e.g. "Individual tax prep from $X · proactive planning engagements from $X/mo" — only if true); say explicitly whether the first consultation is free.
- Alt text for the 11 homepage images (all currently missing alt — see §9); fix "The Stradegy" typo on Case Studies.

**Scores**

| Section | Score |
|---|---|
| Positioning | 5/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 2/10 |
| Trust | 5/10 |
| Pricing | 1/10 |
| Forms | 1/10 |
| Mobile | 2/10 |
| Accessibility | 3/10 |

**Overall: 3.1/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story — a content-rich firm with no conversion surface.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Forms 1/10 is earned by the zero-form count; Pricing 1/10 by the zero-dollar-amount count.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Rapacki at **Performance 28/100, LCP 14.1 s, page weight 4 266 KB**. Corroborating fresh evidence: **58–61 scripts per page**, 44.6 KB inline CSS, 0 stylesheets linked (all CSS inlined), and **zero lazy-loaded images on every page**; homepage 11 images all missing alt. Treat 28/14.1 s/4.3 MB as a snapshot to re-verify with a fresh run before quoting — the structural causes (Enfold stack, script count, eager images, full-viewport hero photo) are visible in today's DOM.

---

## Detailed findings

### 1. Positioning (4/10 → scored 5/10)

**What I checked:** Homepage hero (desktop + mobile renders, DOM outlines), title/meta sets, Firm/What We Do intros, Contact audience notes.

**What is working**

- The differentiator is real and stated: "Small Firm. Big Difference." + "As a small accounting firm by design, Rapacki + Co. offers responsive service and direct access to professionals who understand your finances, your business, and your goals" (homepage).
- Audience is explicitly named: "individuals, families, and small businesses across Minneapolis and the Twin Cities" (homepage meta/body).
- Longevity is consistent and checkable: "Since 2000" (homepage + Firm), © 2000– in footer.

**Findings**

- **Hero headline is photo overlay text, not the page's H1** (Severity: High). Evidence: §Summary #3 — rendered hero line is H2 (duplicated ×2 in DOM); the actual H1 appears below the photo. Why it matters: the 5-second promise is wedding-photo italic over a sunset, and the crawlable topic signal is buried at position ~3.
- **Three H1s fragment the page's topic** (Severity: Medium). Evidence: homepage H1s = "Edina CPA and Accounting Firm Serving Minneapolis and the Twin Cities," "What We Do," "Praise." Why it matters: section banners promoted to H1 tell AT/search the page is three pages; combined with the overlay-H2, the outline is inverted (banner > content).
- **"Small firm" is the positioning, but the chrome argues against prospects** (Severity: Medium). Evidence: top bar leads with Contact-phone, Make a Payment, Newsletter, Canopy Client Portal (desktop render); nav order Welcome/Firm/What We Do/Praise/Case Studies/Client Resources/Contact. Why it matters: the swap test — replace "Rapacki" with any suburban CPA name and nothing visual breaks; the differentiators (direct access, since-2000, case-study thinking) live in body copy below the fold chrome.

**Recommended fix:** Static hero with the H1 ("Edina CPA and Accounting Firm Serving Minneapolis and the Twin Cities — since 2000"), subhead carrying the small-firm/direct-access claim, CTA pair; one H1 per page with sections dropped to H2/H3; top-bar utility links shrunk and deprioritised below the booking verb.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (renders + DOM), nav structure, service/contact/case-study paths.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Top bar (Contact phone, Make a Payment, Newsletter, Canopy Portal) | Fix | Existing-client utilities outrank the prospect verb |
| 2 | Header (logo "Rapacki + Co.", slogan, nav incl. Praise anchor, Case Studies, Client Resources) | Keep, reorder | Right menu; Contact last is backwards for conversion |
| 3 | Hero photo (sunset lake) + italic overlay line + scroll chevron | Fix | No CTA in hero; overlay duplicates the H1 below it |
| 4 | Intro (H1 + "Since 2000…" paragraphs, duplicated blocks in DOM) | Keep | Good copy; duplicated markup (§9) |
| 5 | Client Resources tiles (Make A Payment, SafeSend Returns 1040, Newsletter, Tax Tips, Tax Video, Canopy Portal) | Fix (keep, demote) | Client chores occupy prime homepage slots above services |
| 6 | What We Do (4 service tiles) | Keep | Clear menu; no per-service page/price/CTA |
| 7 | "Practical Financial Guidance…" + Praise testimonials (named, with carousel Prev/Next) | Keep | Strongest proof block; carousel chrome competes (§5) |
| 8 | Footer (address, phone, staff emails, © 2000–) | Keep, add hours/booking | Real signals ✓ |

**Findings**

- **Conversion requires leaving the intended path** (Severity: High). Evidence: no form anywhere; booking = phone/email; the Client Resources tiles send prospects into payment/portal flows meant for existing clients. Why it matters: a first-time visitor's homepage presents five ways to be an existing client and zero ways to become one.
- **Case studies are one-way proof** (Severity: Medium). Evidence: `/case-studies/` has the right structure (Analysis → Strategy ×3, confidentiality note) and a `LET'S DISCUSS…` button — with no verified destination. Why it matters: the best persuasion page on the site ends in a phone number if the button is inert.
- **Mobile first screen truncates the pitch** (Severity: High). Evidence: §Summary #3 (412px render clipping). Why it matters: phone visitors see a sunset and half a headline.

**Recommended fix:** Hero CTA pair (book + call); Client Resources moved below What We Do/Praise or into footer utility; consultation form band on homepage, what-we-do and case-studies endmatter; fix mobile overflow before anything else visual.
**Impact / Effort:** High / Medium.

### 3. Copy (5/10)

**What I checked:** Homepage blocks, What We Do service list, Case Studies (×3), Firm team bios, Contact, metas/titles.

**What is working**

- Case-study writing is specific and honest: "We reviewed her previous two years of tax returns… compared the projected tax consequences of continuing as a sole proprietorship with electing to be taxed as an S corporation over the following three years." No invented savings figures — "could substantially exceed" stays qualified.
- Service copy is plain-spoken: "Personalized tax preparation, proactive tax planning, accounting support, and long-term financial guidance" (homepage).
- Testimonials name the person and the mechanism (incorporation advice, attorney referral, tax-notice resolution) — quotable, credible.

**Findings**

- **One visible typo in a case-study heading** (Severity: Low). Evidence: extraction shows "The Stradegy" (Case Studies, rental-property study). Why it matters: minor alone; in a precision-trust business it's the wrong place to slip.
- **"Client Resources" page is secretly a careers page** (Severity: Medium). Evidence: title/meta — "Minneapolis Accounting Firm Employment Opportunities / Rapacki + Co. accounting is seeking a Senior Tax Manager with track to Partner…" on the URL the nav calls Client Resources, with empty H1 (H2 slogan only, duplicated). Why it matters: staffing copy wearing a client-resource label confuses both audiences; prospects clicking Client Resources meet a job ad.
- **Duplicated blocks and ALL-CAPS widget labels** (Severity: Medium). Evidence: homepage intro strapline duplicated ×2 ("Edina CPA Firm Rapacki + Co. Serving…" H2 ×2; slogan H2 ×2 on every page); "CLIENT RESOURCES" H3 under H1 (skip, §9). Why it matters: template duplication reads as padding to AT/text users and inflates the DOM editors must maintain two of.

**Recommended fix:** Fix "Stradegy"; split careers onto its own /careers/ URL and restore Client Resources as a resources index (or relabel nav); de-duplicate responsive blocks into single markup; drop caps-lock widget headings to sentence case.
**Impact / Effort:** Medium / Low.

### 4. CTAs (2/10)

**What I checked:** Every CTA on homepage renders + header/footer, Firm/What We Do/Case Studies buttons, Contact page (text, type, destination where verifiable).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | SCHEDULE A CONSULTATION | Firm page + What We Do | Button (ALL CAPS) | **Destination Not verified** — no consult/schedule/calendar href found in curl DOM | Keep verb; point to verified scheduler/intake form |
| 2 | LET'S DISCUSS YOUR TAX PLANNING NEEDS | Case Studies | Button | Same — destination Not verified | "Book a planning call" → same form, anchored |
| 3 | Contact Us: 952-945-5011 | Top bar, every page | `tel:` text link ✓ | Only verified conversion link site-wide | Keep; add form verb beside it |
| 4 | Make a Payment / Canopy Client Portal / Newsletter | Top bar + resources tiles | Links | Existing-client actions outrank booking (§2) | Keep in footer/utility; shrink chrome |
| 5 | LEARN MORE | Client Resources | Button | Destination Not verified (employment page) | "See client resources" only if page is resources |
| 6 | Previous / Next | Praise carousel | Carousel controls | AT label noise ("Previous Previous" pattern in buttons extract) | Visible quotes, no carousel (see §5) |
| 7 | joe@rapacki.com (+ 3 staff) | Footer/Firm/Contact | `mailto:` ✓ | Real; personal-name mailto as primary contact is fine for a small firm | Keep; form is the scalable path |

**Findings**

- **The primary verb cannot be verified to work** (Severity: Critical). Evidence: §Summary #1. Why it matters: if `SCHEDULE A CONSULTATION` is a dead anchor/JS action that fails, the site has exactly one working conversion mechanism (phone) — the single most important thing to test in a real browser at pitch time.
- **Hero has no CTA** (Severity: High). Evidence: desktop render (§Summary) — photo + italic strapline + chevron only. Why it matters: the highest-attention screen spends itself on scenery.
- **No microcopy, no expectations, no urgency anywhere** (Severity: Medium). Evidence: no "free first consultation" statement verifiable, no response-time promise, no seasonal tax-season line in extracts. Why it matters: CPA buyers defer; the site gives no reason to act now and no friction-reducer to act at all.

**Recommended fix:** Hero pair [Schedule a consultation] + [Call (952) 945-5011]; verify/fix every consultation button to one working destination with expectation microcopy ("Free 30-minute intro call — we reply within one business day," only if true); static testimonial block replacing the carousel.
**Impact / Effort:** High / Low–Medium.

### 5. Trust (5/10)

**What I checked:** Testimonials (homepage Praise), case studies (×3), team page, footer credentials, rating/award mentions across 11 dumps.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| 3 named testimonials (Lisa Eckert, Joan G., Estanislao Pons Estel) with specifics | Social proof | Homepage Praise (`#praise`) | Strong — named + mechanism + duration ("about 8 years") |
| 3 written case studies with confidentiality/"results will vary" note | Competence proof | `/case-studies/` | Strong — process shown, outcomes honestly qualified |
| "Since 2000" + © 2000– | Longevity | Homepage, Firm, footer | Medium-strong — consistent, 25+ years by 2026 |
| Named team (L. Rapacki Jr., Ertl, Hove, Eluri) + direct emails | Human accountability | `/firm/` | Strong for a small firm |
| Address 6800 France Ave. S #120, Edina MN 55435 + phone + emails | Business reality | Contact + footer | Medium ✓ |
| Google aggregate rating (lead sheet: 4.5★ / 50 reviews) | Rating | **Not printed as text anywhere in 11 dumps** | Absent on-page — verify count before publishing |
| CPA licence numbers / AICPA / MN Society memberships | Credential | **None found** in extracts (firm is titled "Edina CPA" throughout) | Absent — absence in extracts, not proof of non-membership |
| Nantucket service note | Reach | Contact ("Serving Nantucket Island Clients") | Medium — distinctive, human |

**Findings**

- **Proof is present but mis-sequenced** (Severity: Medium). Evidence: testimonials sit mid-homepage inside a carousel (Prev/Next controls, "Previous" label noise in extracts); case studies are a nav item away; neither sits beside a booking action (there is no form to sit beside). Why it matters: trust ↑ without a door (§7) is wasted at the exact scroll depths where decisions happen.
- **The aggregate rating asset is again invisible** (Severity: Medium). Evidence: table — no rating text in dumps; `/reviews/`-style pattern doesn't exist here. Why it matters: same December leak as [9]: if 4.5★/50 is current, printing it is free credibility the site refuses.
- **Credentials are claimed by title, never evidenced** (Severity: Medium). Evidence: "CPA" appears in titles/nav throughout; no licence no./membership found. Why it matters: CPA is a regulated title — evidencing it (names + licence/association lines on Firm) converts a claim into a check.

**Recommended fix:** Static Praise block (3 quotes visible, names + one-line outcome each) adjacent to the form band; verified aggregate line if published; Firm page credential lines (licence/associations — owner-confirmed); keep the case-study confidentiality note — it's a model.
**Impact / Effort:** High / Low.

### 6. Pricing (1/10)

**What I checked:** All 11 dumps for dollar amounts, fee-shape language, free-consultation statements.

**Findings**

- **Zero dollar amounts site-wide** (Severity: Critical). Evidence: `dollar amounts: []` across 11 dumps; "free" occurs only in "stress-free" (testimonial). No engagement ranges, no per-return/bookkeeping figures, no statement of whether the consultation is free. Why it matters: professionals can ethically publish ranges ("most individual engagements fall between $X–$Y"); publishing nothing forces the price conversation onto a call many buyers won't make.
- **Payment infrastructure without price transparency** (Severity: Medium). Evidence: `/payments/` tells clients how to pay the firm/IRS/state — with no hint of what firm fees look like. Why it matters: the site is transparent in exactly the wrong direction (collection easy, pricing opaque).
- **No seasonal offer** (Severity: Medium). Evidence: no tax-season intake line, no new-client offer in extracts. Why it matters: Dec–Apr is CPA demand peak; the site is seasonally silent.

**Recommended fix:** Owner-confirmed fee-shape lines ("Individual tax preparation typically $X–$Y · small-business monthly accounting from $X/mo · first consultation [free/30 min — only if true]"); one seasonal line in hero/contact during tax season; keep engagement-letter caveats beside figures.
**Impact / Effort:** High / Medium (owner numbers required).

### 7. Forms (1/10)

**What I checked:** Form presence on all 11 dumps, consultation-button destinations (href grep), tel/mailto fallbacks, Contact page content.

**Field audit:**

| Surface | Presence | Evidence |
|---|---|---|
| Homepage, Firm, What We Do, Case Studies, Client Resources, Payments, SafeSend, Newsletter, Tax Tips, Tax Video | **0 forms / 0 inputs** (all) | Extract per page: forms=0 |
| `/contact/` | **0 forms** — address, phone (952.945.5011 + Nantucket 508.228.9090), `joe@rapacki.com`, "Call or email to discuss…" | Contact text extract |
| `SCHEDULE A CONSULTATION` buttons | Destination **Not verified** (no href match in curl DOM; may be JS/modal — untested) | grep over dumps |
| Fallbacks | `tel:952-945-5011` (also `tel:+19529455011`), `mailto:` staff addresses | Real links site-wide ✓ |

**Findings**

- **There is no form to audit** (Severity: Critical). Evidence: table above. Why it matters: §7's reduced-friction spec starts from zero — a small firm can run this on any WP form plugin, but today the only conversion verbs are call/email, and the booking buttons are unverifiable.
- **Contact page is a business card** (Severity: High). Evidence: contact text extract (address/phone/email + two audience cards: Edina office, Nantucket clients). Why it matters: the page literally titled for contact offers no contact mechanism beyond the two oldest ones.
- **Staff mailtos are both trust and leak** (Severity: Low). Evidence: four named staff emails on Firm. Why it matters: directness fits "small firm, direct access" — but without a form, every inquiry lands in four inboxes with no triage (individual vs business vs IRS issue).

**Reduced-friction version (target spec — build, don't fix):** server-rendered intake on homepage + what-we-do + case-studies endmatter + `/contact/`: Name (required), Email (required), Phone (optional, `type="tel"`), "What do you need?" (select: Individual taxes / Business accounting / Tax planning / IRS issue / Other), Message (optional); visible labels, `autocomplete="name|email|tel"`, honeypot, microcopy above submit: "Confidential · First consultation [free, 30 minutes — only if true] · We reply within one business day"; submit: "Schedule my consultation." Route to the right mailbox (joe@) with an auto-confirmation; test delivery + confirmation state end-to-end. Keep tel/mailto as parallel doors.
**Impact / Effort:** Critical / Medium.

### 8. Mobile (2/10)

**What I checked:** 412px headless homepage render vs desktop render; DOM image/script counts across 11 pages.

**What is working**

- Mobile header renders branded (wordmark + tree mark, nav collapses) and the teal system survives the narrow viewport.
- `tel:`/`mailto:` are real links; touch targets in the top bar exist (Contact Us phone).

**Findings**

- **Hero/H1/body text clipped at the right edge at 412px** (Severity: Critical). Evidence: mobile render — overlay strapline runs off ("…and the Twin" cut), H1 reads "Edina CPA and Accounti…" clipped, body lines truncated mid-word. Why it matters: the entire pitch is unreadable on the device class that dominates local search clicks; this is a horizontal-overflow bug, not a styling taste issue.
- **Hero photo eats the first screen with no CTA** (Severity: High). Evidence: 412px render — full-width sunset photo, overlay line, then clipped H1; no button reachable above the fold. Why it matters: phone visitors must scroll past scenery + a broken headline to find a phone number.
- **58–61 scripts, 0 lazy images on every page** (Severity: Medium). Evidence: inlineCSS 44.6 KB, sheets 0 linked, lazy=0 across dumps; §Summary snapshot (Perf 28, LCP 14.1 s, 4 266 KB). Why it matters: on throttled mobile data the sunset hero is the LCP — and it converts nothing.

**Recommended fix:** Diagnose/fix the overflow first (likely fixed-width Enfold row/overlay); mobile hero = H1 + one-line proof + [Schedule] [Call (952)…] pair over a cropped (not full-stage) photo; sticky bottom [Call] [Book] bar; lazy below-fold images; re-measure LCP after hero shrinks.
**Impact / Effort:** Critical / Medium.

### 9. Accessibility (3/10)

**What I checked:** Heading order (DOM + detector), image alt/dimension/lazy counts, skip link, viewport, inline-CSS focus/motion/tracking, contrast-adjacent checks (detector).

**What is working**

- Content is text-real (no canvas-only pages); tel/mailto links are genuine; testimonials/case studies are readable paragraphs for AT (modulo outline issues below).

**Findings**

- **Heading outline is inverted and flat (detector + DOM)** (Severity: High). Evidence: detector — flat-type-hierarchy 1.00:1 (all roles 16px in dumped styles), skipped-heading ×2 (H1→H3 "CLIENT RESOURCES"; H1 "What We Do"→H4 tiles); DOM — homepage H1 ×3, hero strapline H2 ×2, slogan H2 ×2 (every page), Client Resources page H1 = 0, Payments H1 = 0, Newsletter/Tax Tips/Tax Video H1 = 0. Why it matters: AT navigation by heading is unusable on 4 of 11 pages (no H1 at all) and misleading on the homepage.
- **Every image is missing alt text** (Severity: High). Evidence: altMiss = imgs on all 11 dumps (homepage 11/11, resources 13/13, case-studies 5/5); 4 images/page also lack width/height; lazy=0 everywhere. Why it matters: blind users get silence for the hero/team imagery; layout-shift risk on load.
- **No skip link, no focus/motion rules in inline CSS** (Severity: Medium). Evidence: skip=false on all dumps; inlineCSS 44,571 b with `:focus-visible` absent, `prefers-reduced-motion` absent, `transition: all` ×0. Linked/enfold CSS behaviour **Not verified** (0 stylesheets linked — CSS fully inlined, so this check is unusually complete).

**Recommended fix:** One H1/page with a stepped type scale (detector re-run, ≥1.25 steps, no skips); alt text (or `alt=""` for pure decoration, hero photo included) + width/height on all images; skip link; `:focus-visible` + reduced-motion spec'd; static testimonial block replacing the carousel (kills Prev/Next label noise).
**Impact / Effort:** High / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: verify/fix SCHEDULE A CONSULTATION destinations; homepage H1 hero with CTA pair; fee-shape lines (owner-confirmed) + free-consultation statement; "Stradegy" fix; alt-text pass; careers/client-resources relabel | Major projects: server-rendered intake form (home + services + case studies + contact) with routing/confirmation; mobile overflow fix + sticky [Call] [Book] bar; rebuild pitch (below) |
| **Low impact** | Fill-ins: top-bar utility demotion; credential lines on Firm (owner-confirmed); aggregate rating line (verify first); tax-season line | Later: resources content expansion (tips/video exist — surface them properly); Nantucket landing note depth |

### Ordered action list

1. Verify SCHEDULE A CONSULTATION buttons end-to-end in a real browser; build server-rendered intake form (tel/autocomplete, confidentiality + reply-time microcopy, "Schedule my consultation") on homepage + what-we-do + case-studies + contact; test delivery | Forms/CTAs | Critical | High impact / Medium effort | The firm's #1 verb books, from any landing page
2. Fix 412px horizontal overflow (hero/H1/body clipping) — diagnose Enfold row widths before any redesign | Mobile | Critical | High impact / Low–Medium effort | Phone visitors can read the pitch at all
3. Homepage hero rebuild (cheap version): one H1, small-firm subhead, [Schedule] + [Call] pair; demote Payment/Portal/Newsletter chrome; Client Resources tiles below services | Positioning/Flow | High | High impact / Low effort | First screen sells; client chores stop outranking prospects
4. Fee-shape publication (owner-confirmed ranges + consultation terms) and a seasonal line; keep engagement caveats | Pricing | High | High impact / Medium effort | Buyers can shortlist without a discovery call
5. Static Praise block (3 named quotes visible) beside the form; Firm credential lines; verified aggregate rating line if published | Trust | High | Medium impact / Low effort | Proof sits at the decision point
6. One H1/page + stepped type scale + no skips; alt/width/height on all images; skip link; focus-visible/reduced-motion | Accessibility | High | Medium impact / Low–Medium effort | AT/search get one clean outline; detector passes |
7. Split careers from Client Resources (own URL); fix "The Stradegy"; sentence-case widget headings | Copy/Flow | Medium | Medium impact / Low effort | Nav labels match page contents |
8. Mobile CTA persistence: sticky bottom [Call (952) 945-5011] [Schedule]; lazy-load below fold | Mobile | Medium | High impact / Medium effort | Phone-first buyers act without scrolling |
9. Rebuild pitch: lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP targets verified fresh; static hero, service pages with fee-shape, case-study template, intake form, testimonials molecule | Mobile/Speed | High | High impact / High effort | Structural fix for 58-script Enfold debt (snapshot Perf 28) |

---

## Recommended tests

1. **Forms:** If a server-rendered intake form appears on homepage/what-we-do/case-studies and SCHEDULE A CONSULTATION is verified working, then consultation bookings will increase, because the action stops depending on phone tag and unverifiable buttons.
2. **Hero:** If the homepage leads with a single H1 + Schedule/Call pair (instead of a CTA-less photo hero), then first-screen actions will increase, because the offer and the door are visible before the scroll.
3. **Pricing:** If owner-confirmed fee-shape lines and explicit consultation terms publish, then qualified inquiries will increase, because Twin Cities buyers can self-select fit before calling.
4. **Mobile:** If the 412px overflow is fixed and a sticky [Call] [Schedule] bar persists, then mobile actions will increase, because the pitch becomes readable and the verbs stay reachable.

*(Low-traffic note: single-metro professional firm — treat as prioritized recommendations; compare form/phone inquiry counts before/after over 60 days, ideally spanning a tax-season shoulder. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop top-of-fold + mobile 412px top-of-fold) + curl DOM dumps for 11 pages + Impeccable detector on the dumped homepage + inline-CSS checks. Detector findings (measured on dumped styles): flat-type-hierarchy 1.00:1 (all roles 16px), skipped-heading ×2 (H1→H3, H1→H4); no contrast failures flagged in the dump (teal/graphite system on white is broadly legible — the mobile failure is layout clipping, D2). Brand facts from renders: teal (#189cb5-family) top bar, white header, "Rapacki + Co." wordmark with teal-leaf/brown-trunk tree mark, slogan "Small Firm. Big Difference.", full-bleed sunset-over-water hero photo, italic white overlay strapline, scroll chevron, ALL-CAPS buttons ("SCHEDULE A CONSULTATION"), caps widget headings ("CLIENT RESOURCES").

**What is working (design):** the teal/white/graphite system is calm, consistent and appropriate to a CPA firm — nothing gaudy, nothing broken on desktop. The tree mark + slogan give a small, ownable identity. Keep the teal system, the tree mark, the slogan, and the sunset photography *as a secondary texture*; fix the CTA-less hero, the mobile overflow, and the flattened/duplicated outline.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Hero is a photograph with a strapline and no action** (desktop render: sunset lake + italic overlay + chevron) | The persuasion budget of screen one is spent on scenery (§2); the overlay line duplicates the H1 below it | Static hero: H1 + subhead + CTA pair + proof line; sunset photo demoted to a cropped band/side panel |
| D2 | **Mobile horizontal overflow clips the message** (412px render: strapline, H1 and body paragraphs run past the right edge) | The pitch is literally unreadable on phones (§8) | Fluid rows (no fixed-width Enfold columns at 412px); acceptance = 412px render shows full lines, zero horizontal scroll |
| D3 | **Flat type hierarchy** (detector: all roles 16px, 1.00:1) | Nothing dominates: H1, H2s, tiles and body compete at one volume (§9); ALL-CAPS labels substitute for scale | Stepped scale ≥1.25 (display/H1/H2/body), sentence case; caps reserved for the phone/booking verb |
| D4 | **Heading outline inverted** (DOM: 3 H1s home; 0 H1 on Payments/Newsletter/Tips/Video/Resources; slogan H2 ×2 every page) | AT/search cannot outline the site (§9); banners-as-H1 ("What We Do," "Praise") demote content | One H1/page (promise-first); sections H2; slogan as styled paragraph, not heading |
| D5 | **Two chrome tiers compete with the prospect verb** (teal top bar: Payment/Portal/Newsletter; header nav ends at Contact) | Existing-client utilities visually outrank becoming a client (§4) | Utility bar shrunk/greyed; single green-or-teal primary [Schedule a consultation] in header + hero + sticky mobile bar |
| D6 | **Carousel testimonials** (Prev/Next chrome; extracts show doubled "Previous" labels) | Proof hides behind interaction; AT noise (§5/§9) | Static 3-quote block (photo/name/outcome), adjacent to form |
| D7 | **Inner pages use banner headings, not buying surfaces** (DOM: H1 = "CPA, Tax and Accounting Services…" + two more H1 sections on What We Do; 0-H1 utility pages) | Service depth (scope/process/fees) never composes into a decision surface (§§2–3) | Service template: promise H1 → scope list → process → fee-shape → form; utility pages get real titles/H1s |
| D8 | **Interface debt: everything inlined, nothing lazy** (DOM: 44.6 KB inline CSS, 0 linked sheets, 58–61 scripts, lazy=0, alt-miss 100%) | Enfold-era weight directly taxes mobile LCP (§8) and maintainability | Rebuild spec: single linked CSS build, code-split JS, sized hero media, lazy below fold, alt-complete imagery, current versions; detector re-run post-build |

### Redesign Direction

**Concept: "Small firm. Big difference. — provable in one screen"** — Rapacki's actual edge (direct access to named professionals since 2000, case-study-grade thinking) becomes the hero, with the calm teal identity kept and the sunset photo supporting rather than starring. Explicitly **not** a Big-4-corporate clone, not a stock-photo-quote template, not a portal-first client site (clients keep their links — in the footer).

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep teal/white/graphite + tree mark + slogan; calmer bands, sentence-case display, people-over-scenic photography. Direction B (client's choice): editorial variant — case-study-led homepage (one study featured in hero-adjacent band), oversized serif/sans mix, journal-like resources |
| Typography | Stepped scale (≥1.25): display 40+/H1 32/H2 24/body 17; caps only for the booking verb/phone; tabular numerals for address/phone/years |
| Layout | Left-aligned bands: Utility (portal/payment, small) → Header (Schedule CTA) → Hero static (H1: Edina CPA… since 2000 · subhead: direct access · CTA pair · trust row: testimonials aggregate/Firm line) → Services (4 cards w/ fee-shape) → Featured case study → Praise (static 3 quotes) → Firm strip (4 named staff) → Form band |
| Colour | Teal = brand/actions (one primary job, used consistently); graphite text on white; sunset palette only inside photography; verify all text pairs ≥4.5:1 (detector) |
| Imagery | Real team/office/Edina context over scenery; sunset texture retained as Careers/About accent; all imagery alt-complete, sized, lazy below fold |
| UI / components | One kit: [Schedule a consultation] primary + tel: secondary (+ sticky mobile [Call] [Schedule]); service card; case-study molecule (situation→analysis→strategy, "results vary"); testimonial block; staff card (photo/name/email); server-rendered intake form |
| Hero / sections | H1 pattern: "Edina CPA & accounting firm — small by design, since 2000" + subhead "Direct access to the professionals handling your return · Twin Cities" + proof line; portal/payment demoted to footer utility |
| Brand feeling | "Calm, senior, reachable": the anti-call-centre. Success test: 5 seconds at 412px → who/what/where/proof/action all present, listed once, nothing clipped |

*Direction fitted to this business (small Twin Cities CPA with named staff, case-study content, client-portal infrastructure); proposed from rendered evidence, not quoted as existing brand guidelines — confirm fee-shape figures, whether the first consultation is free, credential/licence lines, current Google aggregate, and the SCHEDULE A CONSULTATION destinations with the client before publishing.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1 (verify buttons + ship the form band — WP form plugin, same stack), 2 (overflow diagnosis), 3 (hero/H1/CTA from current templates), 5 (static quotes — hide the carousel), 6 (alt/heading pass), 7 are settings/copy inside Enfold. Item 4 needs the owner's fee-shape numbers, which only he can supply. Item 2 may need a template tweak but not a rebuild.

**Then pitch the rebuild:** a 58-script Enfold site with fully inlined CSS, zero lazy-loading and a broken mobile outline is structural debt (snapshot Perf 28/LCP 14.1 s/4.3 MB). Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): two design directions to choose/tweak — (A) evolved-teal modernisation per above (kept tree mark/slogan, static hero, case-study + Praise molecules), (B) editorial case-study-led variant — both on the same fast, conversion-structured skeleton (intake form, fee-shape slots, staff cards, portal/payment demoted to utilities, one-H1 discipline). The case studies, testimonials, team content, and resources carry straight over; the careers page gets its own URL; the client tools (Canopy/SafeSend/payments) stay linked from the footer.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (no GA ID found in dumps — tracking presence Not verified), Search Console, fresh Lighthouse/CWV (snapshot from `50-wordpress-leads.xlsx` only — re-run before quoting), `SCHEDULE A CONSULTATION` / `LET'S DISCUSS…` button destinations and behaviour (no href in curl DOM; possible JS/modal — untested in a real browser this pass), Canopy/SafeSend/payment portal flows (out of scope — client infrastructure, destinations Not verified), CPA licence/membership status (none evidenced in extracts), competitor comparison, ROI modelling, the Nantucket practice's dedicated surface.
- Evidence notes: 11 unique pages dumped via curl (13 URLs incl. `/payments` alias); counts (forms, images, dollars, headings) from those dumps and the extraction pass. Duplication findings are from dumped markup (twin straplines/headings verbatim); responsive-hidden vs always-visible is Not verified from static DOM — either way AT/SEO exposure stands. Mobile clipping is from the 412px headless render; the underlying CSS cause is **Not verified** (overflow vs fixed-width row) — diagnosed at fix time.
- Assumptions: primary goal = consultation bookings (button labels say so; destination assumed intended as booking, to verify); lead-sheet figures (4.5★/50 reviews, Perf 28/LCP 14.1 s) are owner-side snapshots to re-verify before publishing; fee-shape figures, free-consultation terms, credential lines, and response-time promises are the client's to confirm — this report specifies the slots, not the claims. There is no December audit for this site to supersede; findings are first-pass and should be re-verified live (including clicking every consultation button and submitting the future form) at pitch time.
