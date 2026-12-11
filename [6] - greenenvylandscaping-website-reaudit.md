# Conversion Audit: Green Envy Landscaping

**Page audited:** https://greenenvylandscaping.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Estimate request — Contact form (CF7), phone 503-477-4609, `GET STARTED NOW` band; hiring via "Join Our Team" PDF/modal
**Audience:** Portland-metro property managers (multi-family apartments, HOAs) and commercial property owners evaluating a landscape maintenance contractor
**Views reviewed:** Desktop [yes — headless-Chrome renders + dumped DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl reaches this host, but the heaviest stack of the six sites stalls fetches unpredictably, so this pass used headless Chrome: desktop 1440px top-of-fold + full-page renders, mobile 412px renders, `--dump-dom` source for 6 pages, the Impeccable detector on the dumped homepage, and DOM/inline-CSS checks. Where behaviour lives in linked stylesheets (deferred FA/custom-icons) or the hiring modal's trigger, it is flagged Not verified.100+ No scores invented for anything not rendered or measured.

**Pages reviewed (current site structure — 6 dumped in full):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/services/` (+ `#apartment`, `#commercial` anchors) | ✅ visited (render + DOM) |
| 3 | `/gallery/` | ✅ visited (render + DOM) |
| 4 | `/about/` | ✅ visited (DOM) |
| 5 | `/reviews/` | ✅ visited (DOM) — **"Coming Soon!" placeholder** |
| 6 | `/contact/` | ✅ visited (DOM) |
| 7 | Employment Application PDF (`/wp-content/uploads/2022/11/Employment-Application.pdf`) | ✅ linked from nav "Join Our Team" + hiring modal (target verified; PDF not opened) |

*No FAQ, privacy-policy content pages or case-study pages exist in the current nav/footers (footer Privacy Policy/Terms links are reCAPTCHA legal links per render). Blog/news: none found in nav or homepage links.*

---

## Summary (one page)

**First impression (5-second test):** A dark-green Portland landscaper whose homepage first screen is now covered by a **"we're hiring." modal** — job-seekers get the prime position; the property managers the firm sells to get the slider hero behind it ("MULTI-FAMILY / COMMERCIAL…") and a "Learn More" button. The site is a competent Avada brochure with hard-working photography and real affiliations (BBB, NALP, WeatherTrak) — but the funnel still leaks exactly where December said it did, and one page (Reviews) is now literally a "Coming Soon!" placeholder.

**What is working**

- **Positioning is clear in one line:** the hero slider's two halves ("Multi-Family" / "Commercial") + "Our landscaping professionals will help keep your property looking green, vibrant, and neat all year round" tells a B2B buyer the audience split instantly; the two-column intro under the hero repeats it with tenant-focused copy ("keep your tenants happy and feeling right at home").
- **The 12-service icon grid is genuinely scannable** (snow, lime, lighting, tree/shrub, drainage, irrigation, barkdust, fertilizer, aeration, weed/pest, maintenance, containers) — a property manager can self-check scope in seconds.
- **Affiliations render prominently:** "PROUDLY AFFILIATED WITH" BBB Accredited / NALP / WeatherTRAK band mid-homepage and in the footer of every page.
- **Contact page carries real utility:** street address (2708 N Hayden Island Dr — note the footer topsite says just "Portland, OR"), phone, email, hours (Mon–Fri 7–5), "Accepting cash, check, and all major credit cards," and a working CF7 form (see §7).
- **Hygiene is partly fixed:** footer © now reads 2026 on contact copy (homepage footer render shows "© Copyright 2020" — mixed, see §3), skip-to-content present, images mostly dimensioned/lazy (services 19/22 lazy).

**Top 3 issues to fix first**

1. **A hiring modal blocks the homepage's first screen — and "Join Our Team" still sits in the main nav above Reviews/Contact.** Evidence: desktop render shows the centred "we're hiring. LEARN MORE" popup over the hero (full render confirms it is sitewide chrome on the homepage); nav highlights CONTACT as a button but JOB APPLICANTS get the modal. The nav target is still the raw 2022 Employment-Application.pdf (`fusion-bar-highlight`, menu item 835 — December's finding, unchanged). A property manager evaluating vendors meets a job ad first. (Severity: Critical.)
2. **Reviews is an empty promise.** Evidence: `/reviews/` H2 literally reads "Coming Soon!" — zero reviews, zero stars, zero widget markup in the dumped DOM — twelve months after December flagged it. The firm's 4.3★/32-review Google presence (lead-sheet data) is nowhere on the site; homepage/services/contact carry no testimonial text at all. (Severity: Critical/High.)
3. **No homepage H1, and the hero's primary button still says "Learn More."** Evidence: dumped homepage H1 count = 0 (first headings: H4 "Multi-Family Residential Communities"); slider buttons = "Learn More" / "Contact Us"; the only estimate verb ("GET STARTED NOW") sits ~70% down the homepage in the dark estimate band. December's "hero CTA below fold on mobile" is now "hero CTA absent on every viewport." (Severity: High.)

**Quick wins (can be done this week)**

- Demote the hiring modal: trigger only from the Join Our Team page/anchor, or cap it to once-per-session with a visible close (it renders a close × but still owns screen one); move "Join Our Team" out of the main nav into the footer; point what's left at a careers *page*, not a raw PDF.
- Fix the Services `<title>` typo ("Landsacping") and standardize the four different location tags (Tigard / Helvetia / Gresham / Aloha / Damascus[spelled "Damasucs"] on respective pages → one Portland-metro line).
- Give the homepage an H1 ("Commercial & multi-family landscape maintenance, Portland") and make the slider's second button the primary: "Request an Estimate" → `/contact/`.
- Publish 3 real Google reviews on `/reviews/` (replace "Coming Soon!") and repeat one quote by the estimate band + contact form.
- Footer: unify © year (2020 vs 2026 renders differ by page — verify live template), unify the two email spellings found (`pam@` vs `logan@` both live in dumps — keep both, but make the public one consistent), add licence/insurance line if held (verify).

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 4/10 |
| Pricing | 1/10 |
| Forms | 3/10 |
| Mobile | 3/10 |
| Accessibility | 4/10 |

**Overall: 3.3/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). This is the lowest-styled report of the six — not because the business is weak (the proof assets exist), but because the site hides them: empty Reviews, unpriced services, a hiring modal on the money page, and the heaviest stack measured.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded Green Envy at **Performance 25/100, LCP 18.0 s, page weight 4 593 KB** — the worst LCP and heaviest page of the five measured sites. Corroborating fresh evidence is severe: **111 script tags** on the homepage DOM (109 on subpages), 15 stylesheets, Font Awesome + custom-icons enqueued multiple times (6 FA mentions home), WP 6.2.16 (Dec 2022) with CF7 5.1.3 (2019) underneath, and two detector-flagged raster backgrounds at `opacity: 0` shipping invisible weight. Treat 25/18.0 s/4.6 MB as a snapshot to re-verify with a fresh run before quoting — the structural cause is visible in today's DOM without any measurement at all.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero (render), slider slide copy, title/H1/H2 sets for all 6 pages, Services intro copy.

**What is working**

- The two-audience split is the positioning and it's legible: slider halves + paired intro columns ("Multi-Family Residential Communities" / "Commercial Businesses") with tenant/property outcomes in the copy.
- "…experts will help keep your property looking green, vibrant, and neat all year round" (hero subhead) is a clean B2B promise for maintenance contracts.

**Findings**

- **Homepage has no H1** (Severity: High). Evidence: dumped H1 count = 0; outline opens H4→H4→H2. Why it matters: the page's topic signal is missing for search and AT; the slider's marketing text isn't a heading either. Fix: H1 = promise + audience + metro ("Landscape maintenance for Portland apartments & commercial properties").
- **Four suburbs + one misspelled town in titles** (Severity: Medium). Evidence: About "…#1 in Tigard OR," Services "…| Helvetia OR" (+ "Landsacping" typo), Gallery "…| Gresham OR," Contact "…| Aloha OR," Reviews "…| Damasucs OR" (sic). Why it matters: local-SEO signals contradict each other; the typo sits in a title tag. Fix: one service-area line ("Portland Metro" / island+Beaverton+Tigard list if true), fix both typos.
- **Swap test: partially passed** (Severity: Low). Evidence: multi-family/commercial split + WeatherTRAK irrigation is ownable; "green, vibrant, and neat all year round" + the 12-item service grid could be any landscaper's. Why it matters: the differentiators (tenant-retention angle, smart-irrigation partner) are present but not led with.

**Recommended fix:** H1 pattern above; standardized titles ("Green Envy Landscaping | Apartment & Commercial Maintenance — Portland Metro"); fix "Landsacping"/"Damasucs."
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (full render), Services page structure (anchors `#apartment`/`#commercial`), Gallery, About, Contact paths.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Hiring modal ("we're hiring." + LEARN MORE) over dark header + slider hero | **Fix — remove from first screen** | Job ad owns the money screen; hero promise/action cue behind it |
| 2 | Two-column intro (Multi-Family / Commercial, Learn More buttons) | Keep copy, fix buttons | Correct self-selection; both buttons say "Learn More" (destination ambiguity) |
| 3 | SERVICES photo panel + 12-item icon grid | Keep | The most useful block on the site — scope at a glance |
| 4 | Dark "Request an Estimate" band + GET STARTED NOW | Keep (promote earlier) | The only estimate verb on the page — buried at ~⅔ depth |
| 5 | "See more of our past projects!" + GALLERY button | Keep (demote) | Fine, but precedes proof |
| 6 | "Seasonal Designs in Containers" carousel | Fix/deprioritize | A gardener-service carousel between estimate band and affiliations |
| 7 | "PROUDLY AFFILIATED WITH" BBB/NALP/WeatherTRAK | Keep (promote) | Strongest trust block; belongs under the hero |
| 8 | Footer (contact/hours/social, reCAPTCHA legal line) | Fix chrome | © 2020 in homepage render vs 2026 in contact dump — template drift |

**Findings**

- **Conversion screen is interrupted by hiring** (Severity: Critical). Evidence: §Summary #1. Why it matters: first impressions now include a dismiss action before any value; return visitors and crawlers-with-JS get the same theft of attention.
- **Estimate action is deep** (Severity: High). Evidence: header Contact is a green button (good) but the hero and intro sections offer only "Learn More"; "GET STARTED NOW" is the first estimate verb ~70% down. Why it matters: corridor length between promise and action is where B2B evaluators drop.
- **Services page is an essay, not a buying surface** (Severity: High). Evidence: render shows multi-paragraph weed-biology prose (with a pnwhandbooks.org link) under generic H2s; the page's commercial content ("annual pricing plan that fits your budget") appears once, early, and is never operationalized (no scopes/prices — §6). Why it matters: the page educates a gardener; the buyer is a property manager.
- **Reviews dead-ends** (Severity: Medium). Evidence: `/reviews/` = H1 "Reviews," H2 "Coming Soon!," then the estimate band. Why it matters: the nav promises proof; the page delivers a shrug — worse than no link.

**Recommended fix:** Remove/relocate the modal; hero CTA pair; estimate band directly under the service grid (move affiliations up beside it); Services restructured by audience with scope tables; Reviews published or nav link removed until real reviews exist.
**Impact / Effort:** High / Low–Medium.

### 3. Copy (5/10)

**What I checked:** Homepage sections, Services full text (4,386 chars), Contact copy, About headings, metas/titles, gallery alts.

**What is working**

- Service-grid microcopy is plain-spoken and specific ("Cleaning up after Mother Nature's cold season is made easier with our snow cleanup process").
- The estimate band does the job in words: "you will receive quick and quality results. Call now to request an estimate" — benefit + action (this while the button is 50px away visually).
- Services intro names the commercial reality once, correctly: "annual pricing plan that fits your budget — while exceeding your expectations."

**Findings**

- **Services prose is a horticulture essay wired to the wrong buyer** (Severity: High). Evidence: multi-paragraph weed-identification text ("Know your weeds… rhizomes, tubers, or trunks…") addressed to "home landscapes and gardens" readers in a B2B maintenance sale; copy even says "in home landscapes" to apartment managers. Why it matters: scope, frequency, contract and response commitments — the buyer's actual questions — are absent; December's identical finding, still live. Fix: per-audience scope bullets (the homepage grid already has the raw material).
- **Duplicate slider/services copy** (Severity: Medium). Evidence: December's duplicate-content note persists in structure — slider halves = Services H2s = intro columns. Why it matters: three identical promises, zero depth; the Services page should carry the *details*. Fix: slider teases, Services details (scope tables, §6).
- **Hygiene debris** (Severity: Low). Evidence: "Landsacping" title typo; "Damasucs" title typo; four different suburb tags; homepage footer © 2020 (render) vs contact dump © 2026 (verify live); gallery alt repeated verbatim ×4 ("A landscape design done by professionals with large stone in a lush greens and colorful flowers" — grammar included); "IRRIGATIONS SYSTEMS" heading (§9). Why it matters: each says unmaintained in front of a buyer about to sign a maintenance contract.

**Recommended fix:** One copy pass: scope-first Services rewrite per audience, unique alts/captions, typos + location tags, unified ©, heading grammar fix ("Irrigation Systems").
**Impact / Effort:** Medium / Low–Medium.

### 4. CTAs (3/10)

**What I checked:** Every CTA on homepage renders (incl. modal), header/footer, Services, Contact (text, type, destination).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | LEARN MORE (in "we're hiring." modal) | Homepage first screen | Button → hiring info | The emphatic first action recruits staff, not clients | Remove from homepage; lives on careers only |
| 2 | Learn More ×2 / Contact Us | Hero slider slides | Slider buttons | Lead button = read-more; estimate verb absent in hero | Primary: "Request an Estimate" → `/contact/`; secondary: "See services" |
| 3 | CONTACT (green button) | Header nav (every page) | Button → `/contact/` | Works — the one correctly-emphasized prospect action | Keep; rename "Request an Estimate" for symmetry with the band |
| 4 | GET STARTED NOW | Estimate band (~⅔ down homepage; also Services/Gallery/Reviews ends) | Button → contact | Right action, wrong depth; also the vigintile "start" verb is vague | "Request my free estimate"; move band up |
| 5 | Join Our Team | Main nav (3rd item) | Link → raw PDF | Job-seeker real estate above Reviews/Contact (§2) | Footer-only careers link → careers page |
| 6 | Send | Contact form submit | Submit button | Generic verb (frontend-design: say what happens) | "Request my estimate" |
| 7 | 503-477-4609 / Email Us | Top bar + footer | `tel:`/`mailto:` | Real and repeated — good | Keep; add second `tel:` emphasis beside GET STARTED |

**Findings**

- **First-screen hierarchy serves hiring** (Severity: Critical). Evidence: §Summary #1.
- **One verb per destination is not honoured** (Severity: Medium). Evidence: "Learn More" (×3 destinations: hiring, multi-family, commercial) vs "Get Started Now" vs "Contact" — three labels, three depths, one real destination (contact). Why it matters: a property manager must decode which button is the door.
- **Header Contact button is the saving grace** — present on every page and correctly styled — worth saying plainly because December's "no CTA button in header" has been fixed.

**Recommended fix:** Demote modal/nav hiring; promote "Request an Estimate" to hero primary + keep header button (renamed?) + move estimate band up; one verb sitewide, "Send" → "Request my estimate."
**Impact / Effort:** High / Low.

### 5. Trust (4/10)

**What I checked:** Reviews page DOM, affiliation band, gallery proof, About badges, licence/insurance signals, contact-page trust elements.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| BBB Accredited / NALP / WeatherTRAK logos | Accreditations | Homepage affiliation band + footer every page | Medium-strong — real, visible, but uncontextualized (no "A+ since…" copy) |
| Real project photography in gallery + homepage (masonry + containers carousel) | Work proof | `/gallery/`, homepage sections 5–6 | Medium content; zero captions kills the proof value (§3/D6) |
| Google aggregate 4.3★ / 32 reviews (lead-sheet data) | Rating | **Not displayed anywhere** (Reviews page = "Coming Soon!") | Absent — the December gap, now enshrined in a placeholder page |
| Testimonial quotes / case studies | Social proof | **None found in 6 dumps** | Absent |
| Licence #, insurance, "since YYYY" | Credentials | **None found** | Absent (contrast Stay Dry's Lic# CCC1330343 in footer) |
| Hours, payment methods, street address | Business reality | Contact page body | Medium — real-world signals present but only on Contact |
| Modal-first homepage + © 2020 footer | Hygiene (negative) | Homepage render | Actively undermines diligence perception |

**Findings**

- **The proof page is a placeholder** (Severity: Critical). Evidence: §Summary #2. Why it matters: a nav item named "Reviews" that says "Coming Soon!" is worse than no Reviews link — it announces the firm hasn't finished its own credibility homework since at least December 2025(? December audit → today).
- **Affiliations float without context** (Severity: Medium). Evidence: BBB/NALP/WeatherTRAK logos render with no accompanying claim ("BBB A+ · accredited since…", "NALP member", "WeatherTRAK-certified irrigation"). Why it matters: buyers who don't recognize the marks get nothing; buyers who do want the specifics. Fix: one-line captions under the band (only claims that are true — verify BBB grade/years).
- **No licence/insurance/longevity line anywhere** (Severity: Medium). Evidence: not found in 6 dumps. Why it matters: for commercial contracts this is table-stakes due diligence; its absence forces the buyer to ask (friction) or assume the worst.

**Recommended fix:** Publish Reviews (3–5 real Google quotes with names/properties if permitted + aggregate line), caption the affiliation band with verified specifics, add licence/insurance/est. line to footer + Contact, caption gallery projects (property type · city · scope).
**Impact / Effort:** High / Low–Medium.

### 6. Pricing (1/10)

**What I checked:** Services page full text, homepage, About, Contact for any price/scope/contract signal.

**Findings**

- **Zero commercial terms anywhere** (Severity: Critical). Evidence: 0 dollar amounts in 6 dumps; no per-unit/per-month figures, no scope tables, no frequency schedules, no contract-length or response-time commitments. The single pricing-adjacent sentence ("annual pricing plan that fits your budget," Services intro) is never shown. Why it matters: December's #1 leak, unchanged: a property manager comparing three bids has no basis to shortlist Green Envy — "call for a quote" is the entire commercial model, and bids decided on price+scope never see this firm. Fix: per-audience scope packages with starting-price shape ("from $X/unit/mo, scoped after walk-through" — only if true) + contract/response commitments.
- **Contact checkboxes gesture at segmentation** (Severity: Low — positive). Evidence: "What Service are you interested in?" Apartment/Commercial checkboxes (§7) — the one place the site acknowledges two different buyers with different paperwork.

**Recommended fix:** Scope tables + price-shape lines per audience on Services; the same one-liner under the estimate band button and contact submit.
**Impact / Effort:** Critical / Medium (needs owner's real numbers).

### 7. Forms (3/10)

**What I checked:** `/contact/` dumped DOM incl. full form markup (fields, labels, placeholders, autocomplete), response expectations, reCAPTCHA.

**Field audit:**

| Field (contact page) | Type | Label? | Evidence |
|---|---|---|---|
| your-name | text, required | Empty `<label>` wrapper + placeholder "Name" | `<label><span…><input … placeholder="Name"></label>` |
| your-email | email, required | Same pattern, placeholder "Email" | `type="email"`, `aria-required` |
| your-phone | tel, optional | Same pattern, placeholder "Phone" | `type="tel"` (no `required`) |
| services[] | checkbox ×2 (req.) | Visible prompt "What Service are you interested in?" + list-item labels | Apartment / Commercial Landscaping |
| your-message | textarea, required | Empty `<label>` + placeholder "Message" | `rows="10"` |
| g-recaptcha-response | hidden | — | reCAPTCHA present |

> Caveat: December described "6 fields (Name, Email, Phone, Address, City, Message)". **Today's form has no Address/City fields** — 4 visible controls (Name, Email, Phone-optional, Message) + 1 checkbox *group* (2 options). The December field list is outdated and should not be quoted. Submission/delivery not tested this pass (no test enquiry sent) — field counts above are from the rendered form markup.

**Findings**

- **Better than December, still placeholder-driven** (Severity: Medium). Evidence: 4 controls is a sane B2B estimate ask, and the Apartment/Commercial checkbox is genuinely good segmentation. But labels are empty `<label>` shells around placeholder-only inputs (screen readers get the placeholder, sighted users lose the label on typing), `autocomplete` is absent everywhere (name/email/tel should carry `autocomplete="name|email|tel"`), and no input has a visible error association in the markup. Why it matters: form quality is the last impression before the phone rings — December's "no microcopy" is also still true: no response-time, no "what happens next," no trust line near submit in the dumped text.
- **Submit verb undersells** (Severity: Low). Evidence: button value = "Send." Why it matters: "Request my estimate" sets the expectation the thank-you state must match (frontend-design: same name through the flow).

**Reduced-friction version (same fields, fixed presentation):** real visible labels (Name / Work email / Phone (optional) / Property type checkboxes — keep / "Tell us about the property" textarea), `autocomplete` on the three contact fields, microcopy above submit: "Free estimate · We reply within one business day · No obligation." Submit: "Request my estimate." Keep reCAPTCHA; test delivery end-to-end (owner inbox + confirmation copy) before quoting conversion claims.
**Impact / Effort:** Medium / Low.

### 8. Mobile (3/10)

**What I checked:** 412px headless homepage render; DOM nav/script counts; December's mobile-sticky finding re-verified against today's header classes (render shows standard mobile header; sticky behaviour on scroll Not verified in a static capture).

**What is working**

- Mobile hero survives: logo block, slider area, and the first intro card render legibly at 412px.
- `tel:` and `mailto:` are real links in the green top bar ("Call Us" / "Email Us"); skip link present; viewport allows zoom.
- Subpage images are mostly lazy-loaded (Services 19/22) — the builder's one performance mercy.

**Findings**

- **Modal + slider own screen one on mobile too** (Severity: High). Evidence: mobile render shows the dark hero area with slider dots and the intro card below — the hiring modal's JS also ships to mobile (Not verified whether it interrupts there; desktop capture proves the pattern). December's "slider buttons below fold" has become "no estimate button in the hero at all" (§4). Why it matters: the estimating property manager on a phone scrolls past a carousel and a job ad to find a green "Learn More."
- **No sticky mobile action found** (Severity: Medium). Evidence: no bottom bar in render/DOM; header behaviour on scroll Not verified. Why it matters:² long Services page + no persistent Call/Estimate = the December leak persists by design.
- **Speed evidence (snapshot, corroborated severely)**: Perf 25 · LCP 18.0 s · 4 593 KB; today: **111 scripts**, 15 stylesheets, duplicate FA/custom-icons, invisible opacity-0 rasters. The mobile render itself (34 KB screenshot of mostly-dark hero) hints at how little paints fast. Re-run before quoting; structural cause = 2019–2022 Avada child-theme accretion.

**Recommended fix:** Modal off prospect pages; in-flow hero CTA pair on mobile; sticky bottom [Call] [Request estimate] bar; the rebuild (item 10) is the real fix for weight.
**Impact / Effort:** High / Medium.

### 9. Accessibility (4/10)

**What I checked:** Heading order (dump + detector), alt/dimension counts (6 pages), skip link, detector findings, inline-CSS focus/motion/tracking rules, form labels (markup), viewport.

**What is working**

- **Skip-to-content link present** on all 6 dumps (verified earlier sites' pattern; helpful here).
- **Images nearly clean:** 1 missing alt + 1 missing width/height per page (the logo); services/gallery lazy-load most images; zoom allowed.

**Findings**

- **Homepage outline is broken at the top** (Severity: Medium). Evidence: H1 count 0; first headings H4/H4, then H2 "Services" → H4 subheads (detector skipped-heading ×1 instance + H4-before-H1 pattern). Why it matters: AT users get no page title and a flattened outline. Fix: real H1 (§1), demote intro H4s to H2/H3.
- **Contrast fails on the brand green + dark bands (detector-measured)** (Severity: Medium). Evidence: white on `#33a300` = **3.3:1** (need 4.5:1; the green buttons/nav accent); black on `#222222` = **1.3:1** (need 3:1 large / 4.5:1 body — dark-band text); plus form/heading greys in dumped CSS. Why it matters: the signature green carries buttons and labels at unreadable-for-many contrast. Fix: deepen green one step to ≥4.5:1 with white (detector re-run), lift dark-band text to white/light.
- **Form labels are placeholder-only** (Severity: Medium). Evidence: §7 — empty `<label>` wrappers; `autocomplete` absent; checkbox group prompt is bare text (`<br>`-separated, no `<fieldset>/<legend>`). Why it matters: WCAG 3.3.2/4.1.2 territory — the estimate form is the one form that must not fail.
- **Wide tracking + no focus/motion rules in inline CSS** (Severity: Low — partial evidence). Evidence: detector `letter-spacing: 0.31em` on body text; inline CSS (11–19 KB) has no `:focus-visible`, no `prefers-reduced-motion`, `transition: all` ×2 (home). Linked sheets contain the deferred FA/custom-icons (detector couldn't read them locally — noted); global behaviour **Not verified**. Spec in rebuild.

**Recommended fix:** H1 + outline repair; green deepened to pass contrast (buttons included); real form labels + autocomplete + fieldset/legend for the checkbox group; skip-link already present — keep; focus-visible/reduced-motion in the rebuild spec.
**Impact / Effort:** Medium / Low–Medium.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: hiring modal off homepage / nav careers to footer; homepage H1 + hero "Request an Estimate"; Reviews published (3–5 real quotes) or nav link pulled; title typos + location standardization; affiliation captions; ©/email unification | Major projects: Services restructure (per-audience scope tables + price-shape); gallery captioned projects; lightweight rebuild (<500 KB, <2.5 s LCP target) replacing 111-script Avada stack; sticky mobile Call/Estimate bar |
| **Low impact** | Fill-ins: unify estimate verb ("Request my estimate"); paragraph H4→proper headings + "Irrigation Systems" fix; licence/insurance lines (verify-held only); "Send" → "Request my estimate"; green contrast deepen | Later: FAQ page (contract/price/insurance/winter); case-study depth per audience; blog/news cadence (currently none — only if staffed) |

### Ordered action list

1. Remove the hiring modal from all prospect pages (or once-per-session, post-engagement) and demote "Join Our Team" to a footer careers link/page (not the raw PDF) | CTAs/Flow | Critical | High impact / Low effort | Money screen stops recruiting
2. Publish proof: `/reviews/` gets 3–5 real reviews + aggregate line (verify), one quote beside the estimate band + contact form; caption BBB/NALP/WeatherTRAK with verified specifics | Trust | Critical | High impact / Low effort | December's placeholder finally closes
3. Homepage H1 (promise+audience+metro) + hero/slider primary "Request an Estimate" → `/contact/`; move estimate band above affiliations/blog-equivalents; unify one verb sitewide | Positioning/CTAs | High | High impact / Low effort | First screen sells and acts
4. Services commercialization: per-audience scope tables (frequency × tasks × response), annual-plan explanation, price-shape lines ("from $X/unit/mo scoped after walk-through" — only if true), contract terms | Pricing/Copy | Critical | High impact / Medium effort | B2B buyers can shortlist without a call
5. Title/meta hygiene: fix "Landsacping"/"Damasucs," one location standard, unique benefit metas; fix "IRRIGATIONS SYSTEMS" heading | Positioning/Copy | Medium | Med impact / Low effort | Search snippets stop embarrassing
6. Contact form presentation: real labels + autocomplete + fieldset/legend, response-time microcopy, "Request my estimate" submit; verify delivery + confirmation copy | Forms | High | High impact / Low effort | Estimate ask becomes frictionless and legible
7. Mobile: in-flow hero CTA pair + sticky bottom [Call] [Request estimate]; modal never on mobile prospect pages | Mobile | High | High impact / Medium effort | Phone-first managers can act in screen one
8. Gallery: caption ≥10 projects (property type · city · scope · result where true); unique alt text; keep affiliation band but add licence/insurance/est. lines (verified-held only) | Trust | Medium | High impact / Medium effort | Visual proof becomes contract evidence
9. A11y CSS pass: H1/outline repair, green deepened ≥4.5:1 (detector-verified), body tracking ≤0.05em, focus-visible + reduced-motion spec'd | Accessibility | Medium | Med impact / Low effort | Legible brand + operable form |
10. Rebuild on lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP, verified by fresh Lighthouse; consolidate/remove FA/custom-icons duplication, drop revslider or replace with static hero | Mobile/Speed | High | High impact / High effort | Structural fix for Perf 25 / LCP 18.0 s / 4.6 MB / 111 scripts |

---

## Recommended tests

1. **Flow:** If we remove the hiring modal and careers nav slot from prospect pages, then homepage-to-contact/profile clicks will increase, because screen one currently spends its action on recruitment.
2. **Trust:** If `/reviews/` publishes named reviews + the aggregate rating (instead of "Coming Soon!"), then estimate-band clicks will increase, because the proof page stops announcing unfinished credibility.
3. **Pricing:** If Services shows per-audience scope tables with price-shape and contract terms, then estimate requests will increase, because property managers can shortlist without first enduring a sales call.
4. **Hero CTA:** If the slider's primary button becomes "Request an Estimate" (and a real H1 lands), then hero-to-contact clicks will increase, because the first screen finally contains the commercial action.

*(Low-traffic note: single-metro B2B firm — treat as prioritized recommendations; compare before/after over 60 days of form submissions and call-tagged calls. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop top-of-fold + full page, Services top-of-fold, Gallery top-of-fold, mobile 412px) + `--dump-dom` for 6 pages + Impeccable detector on the dumped homepage + inline-CSS checks. Detector findings (measured): low-contrast white-on-`#33a300` 3.3:1, black-on-`#222222` 1.3:1; buried-raster ×2 (opacity-0 backgrounds); cramped-padding ×4 fullwidth sections; wide-tracking 0.31em body; skipped-heading H2→H4; overused-font (Open Sans primary). Brand facts from renders: dark green/black chrome, bright green `#33a300`-family accents/buttons, script logo, Merriweather Sans + Open Sans, RevSlider heroes, 12-icon service grid.

**What is working (design):** the photography is the asset — lush real project work carries every hero; the dark-green/white/green system is coherent and B2B-appropriate; the 12-icon services grid is clear (small business sites rarely achieve this); the affiliation band is properly logo'd; the estimate band (dark green + photo) is the best-looking conversion block in the six-site set. Keep the green, the photography habit, and the grid; fix the interruption, the legibility, and the temple of the template.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **A hiring modal owns the hero** (desktop render): centred "we're hiring." popup + LEARN MORE over the slider; visible × close doesn't change that screen one is a job ad | Persuasion surface spent on recruitment; returning prospects must dismiss the firm before evaluating it. CRO cost in §§2/4 | Modal deleted from prospect pages (careers page keeps recruitment content, styled as its own page); homepage first screen = promise + CTA pair + one real photo, unobstructed |
| D2 | **Slider hero still does the talking, barely** (renders): two audience halves + subhead over garden photo; buttons "Learn More/Contact Us"; mobile capture shows slider area largely unpainted dark (weight symptom, §8) | Carousel = 2016 builder period style (frontend-design anti-pattern: chrome that appears regardless of subject); interaction cost + weight for zero steering benefit | One static hero (best garden photo, full-bleed) with H1 + CTA pair + affiliation mini-row; audience split handled by the intro columns below (already built) |
| D3 | **Green fails its own text** (renders + detector): white on `#33a300` = 3.3:1 on buttons/nav accent; black on `#222` = 1.3:1 on dark bands | The action colour is illegible to many readers — the exact pairs that must read instantly. A11y cost in §9 | Deepen the green one-two steps until white passes 4.5:1 (detector-verified); dark bands get white/light text; reserve bright green for large accents/rules only |
| D4 | **Type: spoken hierarchy, eyeballed scale** (renders + detector): Merriweather Sans display + Open Sans body overused (detector), 0.31em tracking on body labels, H4s as section titles, no H1 | Nothing ranks (detector's flat-hierarchy shadow); template chrome — ALL-CAPS section titles ("SERVICES / LET US MAKE YOU FEEL AT HOME") — substitutes shouting for scale | One specified scale for the rebuild (display/H2/H3/body/small ≥1.25 steps), sentence case, tracking ≤0.05em body; a more ownable pairing than Open Sans default (e.g., a sturdy grotesque + the existing serif-ish display if the firm likes it) |
| D5 | **Sections are preset demos in sequence** (full-page render): slider → 2-col intro → photo+icon grid → dark band → green gallery band → containers carousel → affiliation band → dark footer | Each band re-costumes; the visitor re-learns the page six times (consistency effect in §5). The estimate band proves the firm can do focused design when it tries | One rhythm: white/pale grounds, one divider treatment, consistent heading grammar; keep exactly two expressive moments (hero photo, estimate band) and quiet everything between |
| D6 | **Gallery proves lawns, captions prove nothing** (renders + DOM): masonry of real projects, alts repeated ×4 verbatim, 0 figcaptions, no property/city/scope anywhere | A manager evaluating "my 120-unit complex" gets vibes, not evidence. Trust cost in §5 | Caption every project: type · city · scope (the uploads already hint at housing stock); unique alts; the modal-lightbox pattern stays, captions ride inside it |
| D7 | **Services page wears a blog's clothes** (render): essay paragraphs under "Services" banner photo; the commercial content (annual plan) is one clause in ¶1 | Page-type mismatch (§2): the buying surface educates gardeners. The pnwhandbooks.org link sends buyers off-site mid-evaluation | Service-page template = audience tabs/sections with scope tables first, essay demoted to a "how we manage weeds" explainer link at page end (or cut) |
| D8 | **Mobile: dark unpainted hero + no persistent action** (412px render): top bar (green) + logo over charcoal hero void; no sticky Call/Estimate; modal JS ships regardless | First paint starvation (snapshot §8: LCP 18 s) meets action absence (§§4/8) — the two multiply | Static hero image with explicit dimensions + priority loading; sticky bottom [Call] [Request estimate]; modal never on mobile prospect pages; lazy below fold (already the subpage habit — extend to home) |
| D9 | **Interface-quality gaps measured in DOM (worst of six)** (Vercel guidelines on dumps): 111 scripts/home, 15 stylesheets, FA/custom-icons duplicated, opacity-0 buried rasters ×2, no `:focus-visible`/reduced-motion in inline CSS, `transition: all` ×2, WP 6.2.16 + CF7 5.1.3 exposed, heading outline broken (no H1, H4-first), cramped fullwidth padding ×4 | Weight itself is the design defect (snapshot §8 corroborated structurally); keyboard/AT users get the broken outline + placeholder form (§§7/9) | Rebuild spec: static hero (no revslider tax), single icon/font strategy, every image dimensioned, lazy below fold, one H1/page, no skipped levels, visible focus, reduced-motion, explicit transitions, current WP/plugin versions, metadata stripped. Detector re-run (contrast D3) post-build |

### Redesign Direction

**Concept: "The grounds that keep tenants"** — Green Envy sells occupied, calm properties; the redesign shows maintained multi-family and commercial grounds as the hero, speaks property-manager (scope, contract, response), and lets the green/photography identity survive minus the 2016 builder chrome. Explicitly **not** a residential-garden template (suburban-homeowner cues), not dark/tech, not a slider showroom.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: deep green + white + one deepened action green; photography-led, band-quiet. Direction B (client's choice): bolder "property-first" variant — larger display type, full-bleed maintained-complex photography, gold-free (stay green/white/charcoal) |
| Typography | Display serif/sans pairing with a real stepped scale (≥1.25), sentence case, tabular numerals for phone/hours/years; retire 0.31em body tracking; H1 = promise (audience + metro + outcome) |
| Layout | Left-aligned bands, white/pale rhythm: Hero (static photo, H1, CTA pair, affiliation mini-row) → audience split cards → 12-service grid (kept) → estimate band (kept, promoted) → captioned gallery → affiliations + licence line → contact band. Careers exits the prospect funnel (footer link only) |
| Colour | Deep green chrome, white grounds; action green deepened to ≥4.5:1 with white (detector-verified), bright green demoted to accents/rules; dark bands always white text. One green system, four jobs → one job each |
| Imagery | Real maintained properties first (they exist: gallery + homepage stock is genuinely strong), captioned by type/city/scope; crew-at-work photographs if available (none found this pass — shoot list for rebuild); containers carousel survives as a gallery subset, not a homepage detour |
| UI / components | One kit: [Request an Estimate] filled button (single verb) + tel: secondary, service-grid card (kept pattern), scope-table component per audience, captioned project card, form with real labels/autocomplete/fieldset-legends/visible focus/inline errors, sticky mobile bottom bar, slim/no modal |
| Hero / sections | H1 pattern: "Landscape maintenance for Portland apartments & commercial properties — kept green all year." Under CTAs: "BBB Accredited · NALP · WeatherTRAK irrigation" (verified specifics) + "Free estimates · Mon–Fri 7–5." Services = scope tables under `#apartment`/`#commercial` with price-shape lines |
| Brand feeling | "Quietly excellent grounds": a contractor a manager trusts with keys. Success test: 5 seconds → who for (multi-family/commercial), what (year-round maintenance, scoped), how (estimate or call) — at 412px, with the modal gone |

*Direction fitted to this business (Portland B2B landscape maintenance; existing green identity + real project photography); proposed from rendered evidence, not quoted as existing brand guidelines — confirm affiliation specifics (BBB grade/tenure), licence/insurance lines and any price-shape figures with the client before publishing.*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1–6 that are settings/copy — modal relocation, careers demotion, H1 + hero CTA, Reviews publication, title hygiene, form presentation. Days of work inside Avada/CF7; every December critical gets materially addressed without a redesign.

**Then pitch the rebuild:** Perf 25 / LCP 18.0 s / 4.6 MB / 111 scripts (snapshot — re-run fresh) is beyond patching; the duplicate enqueues and 2019–2022 stack are structural. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): two design directions to choose/tweak — (A) evolved-brand modernisation per above (static hero, deepened green, scope-table Services), (B) bolder property-first variant — both on the same fast, conversion-structured skeleton (uninterrupted hero + CTA pair, service grid, estimate band up high, captioned gallery, published reviews, reassured CF7 successor form, sticky mobile bar). The photography and affiliations — the firm's real assets — carry straight over.

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (none verified on-page this pass), Search Console, fresh Lighthouse/Core Web Vitals (snapshot figures from `50-wordpress-leads.xlsx` only — re-run before quoting), form delivery/confirmation (markup verified; no test submission sent), hiring modal trigger behaviour on mobile (desktop capture proves the pattern; mobile interruption Not verified), whether the modal fires per-session or per-pageview, competitor comparison, ROI modelling, technical SEO beyond titles/meta/headings observed. Deferred linked stylesheets (FA/custom-icons) were not fetched — detector notes incomplete CSS; focus/motion items depending on them are flagged Not verified, based on dumped inline CSS.
- Evidence notes: Chrome renders + `--dump-dom` used for consistency across the set; all counts (scripts, fields, images, headings) are from the rendered DOM dumps. The mobile hero capture shows a largely unpainted dark slider area — reported as a weight/rendering symptom consistent with the snapshot, not as a literal empty-hero claim. The Impeccable detector's contrast ratios are computed from the site's own CSS values; cramped-padding/buried-raster/wide-tracking are detector measurements on dumped styles, reported as such.
- Assumptions: primary goal = estimate requests from property managers (inferred from site CTAs; hiring is the secondary goal currently over-weighted in chrome); the 4.3★/32-review figure and Perf-25 snapshot are from the owner's leads sheet (verify current values before publishing); BBB grade/tenure, licence/insurance status, founding year and any price-shape figures are the client's to confirm — this report specifies the slots, not the claims; December's "Capital-copyright/form fields (Address/City)" are superseded by today's dumps (form = Name/Email/Phone-optional/Message + checkbox group; © mixed 2020/2026 by page — template drift to verify live).
- Superseded December findings (state honestly): header DOES now carry a styled CONTACT button (December: "no CTA button in header" — fixed); the contact form has **no Address/City fields** today (December's 6-field description outdated — now 4 controls + checkbox group; presentation still placeholder-only); footer © reads 2026 in the contact dump (homepage render shows 2020 — mixed); gallery is larger than December's 5 (11 DOM images incl. logo/badges; ~8 project photos) but still uncaptioned with duplicated alts. **Still live, re-verified today:** Reviews page empty ("Coming Soon!" — worse than December's widget suspicion), Services unpriced/essay-form with typos ("Landsacping," four suburb tags), hero lacks an estimate CTA (now compounded by the hiring modal), Join Our Team in main nav → raw PDF, heavy duplicated stack. Original audit file left untouched.
