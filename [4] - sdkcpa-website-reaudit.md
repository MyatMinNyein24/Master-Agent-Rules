# Conversion Audit: SDK CPAs (Schechter Dokken Kanter)

**Page audited:** https://sdkcpa.com/ (full site — every visitor-facing page/subpage, crawled 2026-12-10)
**Date:** 2026-12-10
**Page goal:** Consultation enquiry — Contact form (HubSpot embedded), phone (612) 332-5500, HubSpot chat widget; existing clients → Client Access / Make a Payment portals
**Audience:** Twin Cities business owners and finance leads (family business, manufacturing, non-profit, real estate, public companies, tribal gaming) evaluating a CPA firm; existing clients needing portal access/payment
**Views reviewed:** Desktop [yes — headless-Chrome renders + dumped DOM] | Mobile [yes — 412px viewport renders; not a physical device]

**Access note (evidence method):** curl/Node fetches to this host fail (`schannel: server closed abruptly` / socket hang-up), so this pass used headless Chrome: desktop 1440px top-of-fold + full-page renders, mobile 412px renders, `--dump-dom` source for 20 pages, the Impeccable detector on the dumped homepage, and DOM/inline-CSS checks. Where behaviour lives in linked stylesheets or third-party embeds (HubSpot form/chat), it is flagged as Not verified.100+ No scores invented for anything not rendered or measured.

**Pages reviewed (core visitor-facing pages — 20 dumped in full, remaining linked pages inventoried):**

| # | URL | Status |
|---|---|---|
| 1 | `/` Homepage | ✅ visited (render + DOM) |
| 2 | `/services/` Services hub | ✅ visited (DOM) |
| 3 | `/services/accounting/` | ✅ linked from Services (not dumped) |
| 4 | `/services/audit/` | ✅ visited (DOM) |
| 5 | `/services/client-accounting-and-advisory-services/` (CAAS) | ✅ linked from hub (not dumped) |
| 6 | `/services/consulting/` | ✅ visited (DOM) |
| 7 | `/services/employee-benefits/` | ✅ linked from hub (not dumped) |
| 8 | `/services/forensic-accounting-and-valuation-services/` + 7 sub-pages (litigation, damages, valuations, fraud, royalty, post-acquisition, marital dissolution) | ✅ hub visited; sub-pages inventoried from nav |
| 9 | `/services/tax/` | ✅ visited (DOM) |
| 10 | `/industries/` + 7 industry pages | ✅ hub visited; `/industries/manufacturing/` + `/industries/family-business/` visited |
| 11 | `/about/` | ✅ visited (DOM) |
| 12 | `/about/history/` | ✅ visited (DOM) |
| 13 | `/about/philosophy/` | ✅ visited (DOM) |
| 14 | `/team/` + individual shareholder bios | ✅ visited (DOM; 28 role headings) |
| 15 | `/contact-us/` | ✅ visited (DOM) |
| 16 | `/client-access/` | ✅ visited (DOM) |
| 17 | `/payment/` | ✅ visited (DOM) |
| 18 | `/news/` + articles | ✅ index visited; 3 articles linked from homepage inventoried |
| 19 | `/events/` | ✅ visited (DOM) |
| 20 | `/resources/` (FAQs) | ✅ visited (DOM) |
| 21 | `/careers/` + 4 sub-pages | ✅ visited (DOM) |

*Not dumped individually: 7 forensic sub-pages, 5 remaining industry pages, 2 service pages, individual team bios (28 role headings on `/team/`), news articles, careers sub-pages — inventoried from navigation/DOM links; patterns verified on representative pages. Homepage/DOM counts are from the rendered dump.*

---

## Summary (one page)

**First impression (5-second test):** A navy-and-white Minneapolis CPA firm whose first screen shows a rotating "CAAS" promo slide with a lime-green "Continue Reading" button — followed not by services or proof, but by the firm's latest blog posts. The firm identity, nav, and phone number are clear; what SDK does for *this* visitor, why them, and what to do next are not. The December audit's core findings are all re-verified live today: no hero CTA, duplicated titles, no testimonials/case studies, form buried without reassurance. This site is a competent brochure with a genuinely strong team page stranded away from every conversion path.

**What is working**

- **Team depth is real:** `/team/` carries 28 role headings (shareholders, senior advisors, managers) with photos and credentials (CPA, MBT, ABV, CFF, CFE, CGMA, JD) — and industry pages (Family Business, Manufacturing) do surface their team leads ("Our Team" blocks) with direct `mailto:`/`tel:` links.
- **Industry pages have the right skeleton:** Featured Services → Our Team → Memberships; Manufacturing lists real memberships (Minnesota Precision Manufacturing Association, Association for Supply Chain Management) and Family Business lists Chamber/Club E memberships.
- **Client utility is well-served:** Client Access links to file exchange/W-9/payment help; `/payment/` explains three payment options (QuickFee) with a working "Pay Now" button; both sit in the top utility bar.
- **Content engine exists:** `/news/` is active (current-season posts: AI holiday hosting, SALT deduction reminder, internal controls), and the homepage surfaces articles — the December "hidden blog" problem is partly fixed on the homepage (though News still isn't in the main nav).
- **Technical hygiene is better than most:** skip-to-content link present, viewport allows zoom, 0 images missing `alt`, 0 missing width/height, single combined stylesheet, GA4 + GTM + Ads correctly present.

**Top 3 issues to fix first**

1. **The homepage leads with a promo slide + blog feed; there is no primary CTA in the first screen.** Evidence: hero render shows the rotating "CAAS / Continue Reading" slide (≥3 slides rotate), then the three-column blog section — no "Schedule a Consultation," no phone CTA in the hero, and the only action button is "Continue Reading" to an article. The December audit flagged the identical pattern; it is unchanged. (Severity: Critical.)
2. **Duplicate titles + duplicate H1s are still live, and the homepage has no H1 at all.** Evidence: `<title>CPA Services in the Twin Cities I SDK CPAs</title>` is shared by Home, About and Events word-for-word; dump-derived H1 count on the homepage is **zero** (see §1); Team duplicates its H1; Consulting/Audit/Tax duplicate theirs ("Audit", "Audit"). Search engines and screen readers get the same page identity three times — and none on the homepage. (Severity: Critical/High.)
3. **Proof stops at the Team page door.** Evidence: no testimonials, case studies, client logos or "X clients" metric found anywhere in 20 dumped pages (term searches: `testimonial` absent from rendered text — earlier hits were CSS-class strings; "Trusted by"/client-count strings absent); AICPA/PCAOB appear only as text on History/Audit, never as badges near a CTA; the aggregate Google rating (4★ / 8 reviews per lead data) is never shown. The firm's real assets (35 years since the 1990 formation, 28+ professionals, industry memberships) sit three clicks from the enquiry form. (Severity: High.)

**Quick wins (can be done this week)**

- Add one primary hero CTA: "Schedule a Consultation" → `/contact-us/`, phone (612) 332-5500 as secondary. Remove or demote the rotating promo slide so the first screen answers what/why/who.
- Unique `<title>` + meta per page (the December list still applies verbatim) and add a real homepage H1.
- Contact page: one line above the HubSpot form — "We respond within one business day. Confidential." — plus "You'll hear from [intake partner photo/name]".
- Fix the two stale chrome items: top-bar "WE'VE MOVED!" (the footer carries the new address 333 South 7th Street — the announcement has done its job) and footer `© 2021` → current year.
- Remove legacy UA (`UA-29198333-1` still shipped ×2) from the head.

**Scores**

| Section | Score |
|---|---|
| Positioning | 4/10 |
| Flow | 4/10 |
| Copy | 5/10 |
| CTAs | 3/10 |
| Trust | 5/10 |
| Pricing | 3/10 |
| Forms | 3/10 |
| Mobile | 4/10 |
| Accessibility | 5/10 |

**Overall: 4.0/10** — simple average of the 9 scored sections, used only as a communication aid. (CTAs, Forms and Trust are weighted more heavily in practice; both views tell the same story.) The Design/Redesign Audit below is **not scored** and excluded from this number (workflow rule: design effect counted once in CRO). Forms scores 3 rather than 2 because the HubSpot form + chat widget do render (see §7 caveat) — one point above Stay Dry's no-form situation, well below a verified, reassured form.

**Speed snapshot (separate from the score above):** the owner's own Lighthouse run in `50-wordpress-leads.xlsx` (mobile emulation 412×823, 4× CPU throttle, 1.6 Mbps) recorded SDK at **Performance 20/100, LCP 8.3 s, page weight 3 914 KB** — the heaviest of the five measured sites. Corroborating fresh evidence: 19–22 external scripts per page (GA4, legacy UA, GTM, Ads, HubSpot forms + chat loader, Wordfence), 4 font preloads (Font Awesome Pro sets + Google Fonts), zero `loading="lazy"` on homepage (21 images) and Contact (12 images). Treat 20/8.3 s/3.9 MB as a snapshot to re-verify with a fresh run before quoting — the structural cause (Avada + tag stack) is visible in today's DOM.

---

## Detailed findings

### 1. Positioning (4/10)

**What I checked:** Homepage hero (render), title/H1/H2 sets for all 20 dumped pages, Services/Industries/About/Team/Contact intros.

**What is working**

- Firm identity is unambiguous: "SDK — Schechter Dokken Kanter, CPAs ■ Business Advisors" in the header on every page; nav maps cleanly to Services / Industries / About / Careers / Events / Resources.
- The Services hub H2 set is outcome-shaped: "Solutions Tailored To Fit Your Needs" — the right promise for a mid-market firm, even if the following copy stays generic (§3).
- Individual page subheads are often better than the titles: Audit "Our process for your audit is solid," Tax "Understanding our clients' business positions us to find overlooked deductions and credits to minimize tax liability," Consulting "Partnering with our clients to make businesses stronger and more profitable."

**Findings**

- **Homepage has no H1; its first heading is a slider label** (Severity: High). Evidence: dumped homepage H1 count = 0; first headings are H2 "CAAS," "About," "Team," "Solutions Tailored…" Why it matters: the page's primary topic signal is missing for search and screen readers alike. Fix: single H1 = outcome + proof ("Minneapolis CPAs for businesses that can't afford surprises"), slider labels demoted to H2/H3.
- **Three pages share one title word-for-word** (Severity: High). Evidence: Home, About and Events all carry `<title>CPA Services in the Twin Cities I SDK CPAs</title>` (verified in the titles table, §9 evidence). Why it matters: identical titles cannibalize in search results and tell the clicker nothing. Fix: unique titles per the December list (still valid): Home "SDK CPAs | Minneapolis CPA Firm — Audit, Tax, Advisory," About "About SDK CPAs | 35 Years, 28+ Professionals," Events "SDK Events | Twin Cities."
- **Duplicate H1s on service/team pages** (Severity: Medium). Evidence: Team H1 ×2 ("Team","Team"), Audit ×2, Tax ×2, Consulting ×2, Forensic ×2, Payment ×2 ("Make a Payment" + tagline-as-H1). Why it matters: two competing page titles; the second is usually a hidden slider duplicate. Fix: one visible H1 per page; hide slider duplicates from the outline.
- **Swap test still fails** (Severity: Medium). Evidence: hero slide copy "SDK has long been a partner to our clients, providing assistance, guidance and preparation of tax returns… to help you succeed" could sit on any CPA site verbatim. Why it matters: at 50+ staff and 35 years, the differentiators (industry depth, CAAS for growing companies, forensic bench) never reach the first screen.

**Recommended fix:** H1 pattern: proof-first outcome (Home), "Audit services that hold up under scrutiny" (Audit), etc.; unique titles/metas; one H1 per page with slider text demoted.
**Impact / Effort:** High / Low.

### 2. Flow (4/10)

**What I checked:** Homepage section order (full-page render + heading order), Services → service → CTA path, Industries → industry → team → contact path, Contact page structure.

Section map (homepage):

| # | Section | Verdict | Reason |
|---|---|---|---|
| 1 | Utility bar (WE'VE MOVED! · News · Client Access · Make A Payment · Contact Us · phone) + main nav | Fix hierarchy | 6 utility links + phone before the value proposition; the mover announcement is permanent chrome for a completed event |
| 2 | Rotating hero slider ("CAAS" + Continue Reading, lime button) | **Fix — replace** | First screen is a promo carousel; the only button reads a blog post; no consultation CTA, no proof |
| 3 | Three-column blog cards (latest News posts) | Demote | Articles before services/proof — content marketing ahead of the sale |
| 4 | "Solutions Tailored To Fit Your Needs" white card + Get in Touch | Keep (promote) | Correct promise, wrong depth; should be under a real hero |
| 5 | Six-service grid (Accounting, Audit, Consulting, Employee Benefits, Forensic, Tax) | Keep | Clean self-selection; icon+heading+2-line copy per service |
| 6 | Shareholders carousel + Meet Our Team | Keep (strengthen) | Real faces/credentials — but a carousel with truncated names at the viewport edge (rendered "le Brown") |
| 7 | Footer (address inc. new office, link columns, Pay my bill, social, © 2021) | Fix chrome | © 2021; "WE'VE MOVED!" still the lede when the footer already carries the new address |

**Findings**

- **Arrival screen is a carousel + blog feed** (Severity: Critical). Evidence: §Summary #1. Why it matters: a cold visitor's 5-second test is spent on a rotating promo and three article previews; services appear after ~2 scrolls and the action after ~4.
- **Contact Us link exists in the utility bar — credit where due** — but it is a text link among six, visually equal to "News," and the December complaint ("no CTA") now reads "no *primary* CTA": the route exists, the emphasis doesn't.
- **Team is still not pulled onto service pages** (Severity: High). Evidence: Audit/Tax/Consulting H2 sets show no team blocks (Audit: single H2 "Our process…"; the dumped DOMs carry 2 images each); industry pages *do* carry "Our Team" (Family Business, Manufacturing) — the pattern exists, but only below Industries. Why it matters: the buyer evaluates the partner who'd run their audit; that evaluation should happen on the service page, not after a detour to `/team/`.

**Recommended fix:** Hero (H1 + proof line + CTA pair) → Services grid → Shareholders/team strip → News. Service pages: partner lead block + review/case snippet adjacent to the enquiry CTA. Utility bar: Client Access + Payment + phone only; "We've Moved" becomes a dismissible banner or footer note.
**Impact / Effort:** High / Low–Medium.

### 3. Copy (5/10)

**What I checked:** Homepage sections, 6 service pages' heading sets, 2 industry pages, About/History/Philosophy intros, Contact copy, News index, Resources/FAQ headings, meta descriptions.

**What is working**

- Service subheads are genuinely client-shaped (Tax: "find overlooked deductions and credits"; Consulting: "makes businesses stronger and more profitable").
- Industry pages name the client's world: Manufacturing memberships are specific and checkable; Family Business leads with "personal approach… business tax advising, business valuation."
- News content is current and useful (SALT deduction reminder, internal controls, year-end tips) — real expertise demonstration, currently spent in the wrong slot (§2).

**Findings**

- **Feature-first service copy persists below the good subheads** (Severity: Medium). Evidence: Services grid copy is service-definition text ("Our professionals are technically trained to apply the best accounting solution…"); Audit intros lead with process claims ("Our process for your audit is solid") over outcomes. Why it matters: the subheads promise outcomes; the body reverts to brochure. Fix: one outcome sentence per service drawn from the existing subheads, then the proof that backs it.
- **Firm-centric Industries copy unchanged** (Severity: Medium). Evidence: Industries meta/body "We bring in team members to service you efficiently, effectively and timely. Each shareholder… has an industry focus…" Why it matters: December's critique holds — the visitor reads about SDK's staffing model, not their problem. Fix: per-industry pain-point ledes (the Family Business page's structure is the model; its copy still needs the outcome treatment).
- **Meta descriptions are template stubs** (Severity: Medium). Evidence: Home meta begins "SDK CPAS - HOME -Schechter Dokken Kanter CPAs and Business Advisors offer CAAS…"; About/Events share the identical "SDK CPAs - ABOUT -" stub (a typo, "CPAS," included); Client Access meta contains ", ," double punctuation. Why it matters: the search snippet is the firm's first sales sentence; three pages say the same stub. Fix: 150-character unique metas with benefit + CTA per page.
- **Age signals in chrome** (Severity: Low). Evidence: footer "© 2021"; permanent "WE'VE MOVED!" for the SPS Tower move the footer already announces as complete. Why it matters: a firm selling diligence reads as unmaintained in its own footer.

**Recommended fix:** One copy pass: outcome-first service intros, client-pain industry ledes, unique metas, kill the "SDK CPAS -" stubs, update © year, retire the moved announcement.
**Impact / Effort:** Medium / Low–Medium.

### 4. CTAs (3/10)

**What I checked:** Every CTA on the homepage render, utility bar, service pages, Contact, footer, mobile render (text, type, destination).

CTA inventory (representative):

| # | CTA text | Location | Type | Issue | Suggested rewrite |
|---|---|---|---|---|---|
| 1 | Continue Reading (lime-green) | Homepage hero slider | Button → article | Highest-emphasis button on the page leads *away* from enquiry, into content | "Schedule a Consultation" → `/contact-us/` |
| 2 | (512) 332-5500-style phone | Utility bar (612) 332-5500 | `tel:` text link | Present and real — but styled as a utility item, not a choice | Keep; restyle as secondary CTA beside the primary |
| 3 | Contact Us | Utility bar (6th link) | Text link → `/contact-us/` | Exists (December's "absent" is now "buried") — equal weight to News | Promote to the primary button in header + hero |
| 4 | Get in Touch | "Solutions Tailored" card | Button | Weakest verb for a consultation sale; appears mid-page | "Schedule a Consultation" |
| 5 | Meet Our Team | Shareholders carousel | Button → `/team/` | Fine as a trust action; carousel truncates names at edge (D5) | Keep, after the enquiry CTA exists |
| 6 | Pay Now | `/payment/` | Button → QuickFee | Works; client-appropriate | Keep |
| 7 | Get in Touch (×6 phones/emails) | Family Business / Manufacturing team blocks | `tel:`/`mailto:` per person | Direct-dial team links — genuinely good for B2B | Keep; add per-person "Book a call" only if scheduling exists |

**Findings**

- **The most emphatic button on the homepage reads a blog post** (Severity: Critical). Evidence: hero slider's lime "Continue Reading" is the only filled button in screen one (render). Why it matters: button emphasis is a promise of "the main thing to do here" — currently that promise is "read our articles."
- **Two verbs for one action** (Severity: Medium). Evidence: "Contact Us" (utility) vs "Get in Touch" (card) vs team-block "Get in Touch," all to `/contact-us/` or mailto. Why it matters: pick the consultation verb once ("Schedule a Consultation") and let the phone be the second door.
- **No sticky conversion action** (Severity: Medium). Evidence: `fusion-sticky-header` is desktop-only in practice (December: tablet/mobile sticky disabled — re-verified pattern: mobile render shows non-sticky nav bar + no persistent CTA); the HubSpot chat bubble is present but is a *chat* opener, not an enquiry path. Why it matters: long service pages bury the action again on every scroll.

**Recommended fix:** Header right: [Schedule a Consultation] primary + [(612) 332-5500] secondary. Hero: same pair. One verb sitewide ("Schedule a Consultation"). Client Access/Payment stay in the utility bar for existing clients.
**Impact / Effort:** High / Low.

### 5. Trust (5/10)

**What I checked:** Testimonial/case-study/logo/metric presence across 20 dumps (term search), badge images, team credibility, memberships, licence/credential strings, footer.

Signals found:

| Signal | Type | Location | Strength |
|---|---|---|---|
| 28 role headings with photos + credentials (CPA/MBT/ABV/CFF/CFE/CGMA/JD) | Team proof | `/team/`, homepage Shareholders carousel, industry "Our Team" blocks | Strong content; placement weak (§2) |
| Industry memberships named (MN Precision Manufacturing Assoc., ASCM, Chamber, Club E) | Association proof | Manufacturing / Family Business pages | Medium-strong; absent on homepage/Services |
| AICPA, PCAOB (text mentions) | Credential claims | History, Audit pages | Weak-medium — text only, no badge artwork, not near CTAs |
| "Formed in 1990 by five men… Minnesota Keystone Prize" | Longevity | History page | Strong fact, buried three clicks deep (December said "since 1950s/70 years" — **corrected**: the firm formed in 1990; pitch the honest 35 years) |
| Shareholder carousel (names/credentials) | Faces | Homepage lower section | Medium — truncated names at viewport edge in render |
| Testimonials / case studies / client logos / client counts | Social proof | **Not found on any of 20 pages** | Absent |
| Google aggregate rating (4★/8 reviews, lead-sheet data) | Rating | **Not displayed anywhere** | Absent |
| `info@sdkcpa.com` (header/footer) vs `info@sdkcpas.com` (footer render) | Hygiene | Footer text | Negative micro-signal — two spellings of the firm's own email domain in the footer area (render transcription: `info@sdkcpas.com`); verify live |

**Findings**

- **Zero client proof on any conversion page** (Severity: High). Evidence: term search across 20 dumps — `testimonial` appears only in CSS-class strings, never in rendered text; no "Trusted by," no client count, no case snippet. Why it matters: for a $50k+ audit relationship, the buyer needs one peer's word; the site offers credentials about *itself* only. Fix: 3 anonymized quotes ("CFO, $40M manufacturer — audit closed in 3 weeks, zero findings") on Home/Services/Contact.
- **The strongest trust asset is misplaced** (Severity: High). Evidence: Team page + industry team blocks are excellent; service pages carry 2 images and no people (§2). Why it matters: trust transfer happens where decisions happen. Fix: service-page partner blocks (photo, name, credentials, direct phone — the industry pages already prove the firm can do this format).
- **Credential badges never render** (Severity: Medium). Evidence: AICPA/PCAOB strings on History/Audit only; no badge `<img>`s found in dumps. Why it matters: a badge row beside the CTA is the fastest credibility device available; text three pages away does nothing. Fix: badge strip (AICPA member, PCAOB if registered, MNCPA) in footer + beside contact submit — only marks the firm actually holds; verify before publishing.

**Recommended fix:** Proof strip under hero CTA ("35 years · 28+ professionals · Industry-specialist shareholders"); partner block per service page; 3 anonymized testimonials; badge row near form; fix the footer email spelling (verify which domain receives mail).
**Impact / Effort:** High / Low–Medium.

### 6. Pricing (3/10)

**What I checked:** Services pages, homepage, Contact, Payment page for any fee/financing signal.

**Findings**

- **No fee-shape information anywhere** (Severity: Medium). Evidence: no dollar figures, engagement models, or "how engagements are priced" copy found in 20 dumps; the only money page is `/payment/` (paying an existing invoice via QuickFee — correctly client-facing). Why it matters: CPA buyers comparison-shop blind; a firm that explains its model ("fixed-fee audit scope after a free scoping call" — if true) removes the #1 objection to enquiring. For audit/tax, full price transparency isn't expected — pricing *shape* is.
- **"Pay my bill" in the footer points at the right place** (Severity: Low — positive). Evidence: footer render "Pay my bill" + `/payment/` with three explained options. Why it matters: existing-client money UX is the one part of the funnel with zero friction found.

**Recommended fix:** One line per service on model ("Scoping call → fixed-fee proposal within 5 business days" — only if true) + the same line under the Contact form submit. Keep QuickFee as-is.
**Impact / Effort:** Medium / Low.

### 7. Forms (3/10)

**What I checked:** `/contact/` dumped DOM (forms/inputs/iframes/scripts), HubSpot embed presence, chat widget, mailto fallbacks.

**Field audit:**

| Page | Form present? | Evidence |
|---|---|---|
| Contact (`/contact-us/`) | **HubSpot embed (third-party)** | `forms=2, native inputs=4` — both forms are the site **search** boxes; the enquiry form is HubSpot: `//js.hsforms.net/forms/embed/v2.js` + `js.hscollectedforms.net/collectedforms.js` (27 hubspot mentions). Intro copy "Contact SDK / We're here to help you move forward…" precedes it; no response-time microcopy found in dumped text |
| Homepage | No enquiry form | Same counts; conversion = utility links, chat widget, phone |
| All pages | HubSpot chat widget | `hubspot-messages-loader` + iframe container present; renders as "Welcome to SDK! We are here if you have any questions." bubble over a purple chat button (both renders) |

> Caveat: the HubSpot form and chat are third-party JS/iframes. This pass confirms they **load** (scripts + containers in DOM; chat bubble visible in renders, including mobile) but did not submit a test enquiry or inspect the form's fields/labels/validation. Field-level findings (labels, autocomplete, error handling, mobile usability) are therefore **Not verified** — verify before quoting any field count. What is verified: no first-party form exists anywhere; the December "6 fields" description is outdated (the mechanism has changed to HubSpot) and should not be quoted.

**Findings**

- **Conversion depends entirely on two third-party embeds** (Severity: Medium). Evidence: above. Why it matters: if HubSpot's collected-forms/chat is blocked or slow, the enquiry path is a utility-bar text link and a phone number. The chat greeting ("Welcome to SDK!") is friendly but generic — it doesn't set the expectation a consultation enquiry needs ("replies within one business day").
- **Contact page carries no reassurance in the dumped text** (Severity: Medium). Evidence: pre-form copy is welcome text only; no response-time, confidentiality, or "what happens next" strings found around the embed. Why it matters: December's identical finding survives the platform change — the friction isn't the fields, it's the silence about what happens after submit.

**Reduced-friction version (Contact + service-page footers):** Name · Work email · Phone (optional) · "What do you need?" (Audit/Tax/CAAS/Other — one select) · [Schedule my consultation]. Microcopy: "Confidential. We'll reply within one business day with a named partner and a calendar link." Keep HubSpot chat as the instant-question path; keep phone equal-primary. Whether HubSpot's current fields match this cannot be verified from the dump — check in-portal before promising the client a field reduction.
**Impact / Effort:** High / Low (copy + one portal check).

### 8. Mobile (4/10)

**What I checked:** 412px headless renders of the homepage; DOM counts for images/scripts; viewport meta. Not a physical device — pinch-zoom, real networks and OS behaviours untested.

**What is working**

- Mobile header collapses to logo + "Menu" bar; hero text remains legible; the HubSpot chat bubble renders on mobile.
- Viewport is correct and zoom is **not** disabled (`width=device-width, initial-scale=1`) — a real accessibility/philosophy signal many competitors fail.
- Homepage images all carry width/height (0 missing) and alt — CLS-friendly by builder default.

**Findings**

- **First screen on mobile is still a promo slide with a content button** (Severity: High). Evidence: 412px render — logo block, purple Menu bar, "CAAS" hero, lime "Continue Reading," then blog cards. No consultation CTA, no phone in the hero block. Why it matters: a CFO searching "Minneapolis CPA audit" on a phone gets a carousel; the firm's phone number is one menu level away.
- **No sticky mobile CTA; chat bubble is the only persistent action** (Severity: Medium). Evidence: mobile render shows the chat bubble overlapping the first blog card — the one floating element is a *chat* opener, not an enquiry. Why it matters: on long service pages the action disappears entirely.
- **Speed evidence (snapshot, corroborated)**: leads-sheet mobile Lighthouse 20/100 · 8.3 s LCP · 3 914 KB (heaviest of the five); today's DOM confirms the causes (19–22 scripts, 4 font preloads, legacy UA still shipped, 0 lazy-loaded images on home/contact). Re-run before quoting; the cause is Avada + tag stack, not content.

**Recommended fix:** Mobile hero: H1 + proof line + [Schedule a Consultation] [Call] in-flow; sticky bottom bar (Call · Consultation) on service/contact pages; retire the slider; lazy-load below-fold images; drop legacy UA + consolidate tags.
**Impact / Effort:** High / Medium.

### 9. Accessibility (5/10)

**What I checked:** Heading order (dump + detector), alt/dimension attributes (counted), skip link, `aria-hidden` usage, iframe titles, inline-CSS focus/motion rules, viewport.

**What is working**

- **Skip-to-content link present** (`<a class="−reader-text" href="#content">Skip to content</a>` — verified in dump) — most small-business sites fail this.
- **Images are exemplary by builder standards:** homepage 21 imgs — 0 missing `alt`, 0 missing width/height; Contact 12 — same; team headshots carry real name alts ("Ryan Churness," "Wendy Harden"…).
- Zoom allowed; heading order sane on sampled subpages (single-H1 pattern aside, see §1).

**Findings**

- **Skipped heading levels on the homepage** (Severity: Medium). Evidence: Impeccable detector on dumped homepage — H2 "About" → H6 body copy, H2 "CAAS" → H6, H2 "Team" → H6, H2 "Shareholders" → H4 "Pay my bill" (×4 instances). Why it matters: screen-reader outline navigation breaks; the hero slider's paragraph is an H6. Fix: slider paragraphs to `<p>`, footer heading to H3.
- **Duplicate H1s** (Severity: Medium). Evidence: §1 (Team/Audit/Tax/Consulting/Forensic/Payment ×2). Why it matters: two page titles for AT + search. Fix: one H1 per page.
- **No `:focus-visible` or `prefers-reduced-motion` in inline CSS; `:focus` present** (Severity: Low — partial evidence). Evidence: 31 KB inline CSS on home/contact/services contains `:focus` but no `:focus-visible`, no reduced-motion rules, no `transition: all` (good), no tap-highlight declaration. Linked Avada stylesheet (1 combined file) not fetched — global behaviour **Not verified**. Flagged for the rebuild spec.
- **`aria-hidden` on decorative slider/image layers** (Severity: Low). Evidence: `aria-hidden="true" class="image"` ×3 on homepage (9 total) — correctly applied to decorative layers here; noted as verified-good, not a defect. Iframes: 2 of 3 titled on home (the untitled one is the GTM noscript frame — harmless).

**Recommended fix:** Fix the four skipped-level instances; one H1/page; rebuild spec requires visible `:focus-visible`, reduced-motion support, ≥44px targets, touched metadata (no `maximum-scale` — already compliant).
**Impact / Effort:** Medium / Low.

---

## Priorities

### Impact/Effort matrix

| | Low effort | High effort |
|---|---|---|
| **High impact** | Quick wins: hero primary CTA + proof strip; unique titles/metas + homepage H1; Contact reassurance microcopy; retire "WE'VE MOVED!" + © year; remove legacy UA; one-H1-per-page; fix skipped headings | Major projects: service-page partner blocks + anonymized testimonials; lightweight rebuild (<500 KB, <2.5 s LCP target) replacing Avada+tag stack; mobile sticky Call/Consultation bar; HubSpot form fields audit + reduction |
| **Low impact** | Fill-ins: unify "Schedule a Consultation" verb; footer email-domain spelling check; badge row (only held marks); pricing-shape lines; fix "SDK CPAS -" meta stubs | Later: case-study library per industry; News → main nav + homepage features (already partly there); Insights categorization; Service schema markup |

### Ordered action list

1. Replace/augment the homepage hero slider with H1 (proof-first) + [Schedule a Consultation] + phone + proof strip (35 years · 28+ professionals · industry-specialist shareholders) | CTAs/Positioning | Critical | High impact / Low effort | First screen finally sells and acts
2. Unique `<title>`/meta for all pages (esp. Home/About/Events) + add homepage H1; one H1 per page (fix duplicates) | Positioning/A11y | Critical | High impact / Low effort | Search identity + screen-reader outline fixed
3. Contact page: response-time/confidentiality microcopy + "what happens next" (named partner, calendar link) beside the HubSpot form | Forms | High | High impact / Low effort | The December friction survives only as copy — fixable today
4. Pull partner blocks (photo/name/credentials/direct phone) onto all 6 service pages, copying the industry-page pattern | Trust | High | High impact / Low effort | People-buy-from-people, delivered where decisions happen
5. Add 3 anonymized testimonials + aggregate rating display (verify current Google figures first); badge row near CTAs (only held marks) | Trust | High | High impact / Medium effort | Peer proof where none exists today
6. Header/hero CTA unification: [Schedule a Consultation] primary + phone secondary sitewide; retire "Get in Touch"/"Continue Reading" as lead verbs | CTAs | High | High impact / Low effort | One verb, one hierarchy
7. Mobile: in-flow hero CTA pair + sticky bottom bar on service/contact pages | Mobile | High | High impact / Medium effort | Phone-first CFOs can act in screen one
8. Rewrite Services/Industries intros outcome-first (per-industry pain ledes); demote blog feed below services on homepage | Copy/Flow | Medium | High impact / Medium effort | Proof and services before content marketing
9. Hygiene: © year, retire "WE'VE MOVED!" chrome, footer email spelling, fix 4 skipped headings, pricing-shape line per service | Copy/A11y | Medium | Low–Med impact / Low effort | Removes unmaintained signals
10. Rebuild on lightweight custom WordPress theme (mobile-first, ACF/CPT-editable): <500 KB, <2.5 s mobile LCP, verified by fresh Lighthouse; consolidate tags (drop UA, single-font strategy) | Mobile/Speed | High | High impact / High effort | Structural fix for Perf 20 / LCP 8.3 s / 3.9 MB |

---

## Recommended tests

1. **CTA:** If we put [Schedule a Consultation] + phone in the homepage hero (replacing the slider's "Continue Reading" as the lead button), then hero-to-contact clicks will increase, because the first screen currently offers no enquiry action.
2. **Form:** If we add response-time/confidentiality microcopy and a named-partner next step beside the HubSpot form, then form starts/completions will increase, because B2B buyers hesitate over silence, not over fields.
3. **Trust:** If we place partner blocks (photo, credentials, direct phone) on service pages, then service-to-contact clicks will increase, because buyers evaluate the person who'd run their engagement at the point of decision.
4. **Positioning:** If we give the homepage a real H1 and unique titles/metas, then organic CTR for "Minneapolis CPA" queries will increase, because the page stops presenting itself as three identical pages.

*(Low-traffic note: single-metro B2B firm — treat as prioritized recommendations; compare before/after over 60 days of HubSpot submissions, call-tagged calls, and Search Console CTR. No lift is promised.)*

---

## Design / Redesign Audit

*Not scored; excluded from the Overall CRO score (design effect counted once in CRO §§1–5, cross-referenced here).*

**Evidence basis:** live headless-Chrome renders (desktop 1440px top-of-fold + full page, mobile 412px), `--dump-dom` for 20 pages, Impeccable detector on the dumped homepage, DOM/inline-CSS checks. Detector findings: `flat-type-hierarchy` (body/h2/h4 all measuring 16px in dumped CSS — slider/section text is class-driven in Avada, so the *rendered* hierarchy is stronger than the dump suggests; reported as a scale-spec item, not a rendered-size claim); `skipped-heading` ×4 (H2→H6 jumps — see §9). Brand facts from renders: navy `#003358`-family + white + gold accents, lime-green filled buttons, five-square logo mark (blue/orange/red/green/purple), Avada slider hero.

**What is working (design):** the navy/white/gold system is consistent and corporate-appropriate; the logo's five-colour squares are a usable brand motif; the six-service icon grid reads cleanly; the Shareholders carousel puts real faces mid-page; the Solutions card (white card on dusk-skyline photo) is the best-looking block on the homepage; images carry dimensions/alts (measured, §9) — rarer than it should be.

### Issues (material only)

| # | What is happening | Why it weakens the page | Direction to improve |
|---|---|---|---|
| D1 | **Hero is a rotating promo slider; the only button sends readers to articles** (render): blurred-desk photo + navy panel, "CAAS" + paragraph + lime "Continue Reading" | Persuasion surface spent on a carousel the visitor can't control and a content click. The firm's value proposition competes with its own blog. CRO cost in §§2/4 | One static hero: H1 (proof-first) + one-line proof + [Schedule a Consultation] [Call]; photo of the actual office/team; slider retired (or demoted to one non-rotating CAAS banner lower down) |
| D2 | **Blog feed outranks services and proof** (full-page render): three article cards directly under the hero, services after two more sections | The homepage reads as a publication with a firm attached. Returning-client utility (portal/payment) and prospect persuasion are interleaved without hierarchy | Order by job: hero → services grid → team strip → one proof band → News (3 cards max) → contact band. News earns its place *after* the sale is possible |
| D3 | **Chrome shouts: 6 utility links + permanent mover announcement before the nav** (render): "WE'VE MOVED!" + News/Client Access/Payment/Contact/phone in the top bar | The loudest bar on the site announces a completed logistics event; prospect-relevant actions (consult, call) are camouflaged as utilities | Slim top bar: Client Access · Make a Payment · phone. "We've moved" becomes a one-time dismissible banner (it's already in the footer with the new address). Header right gains the consultation button |
| D4 | **Lime-green is the action colour — alone, and mis-assigned** (renders): filled lime pills for "Continue Reading" (content), white-outline for "Get in Touch," navy text links elsewhere | Three emphasis levels for three unrelated jobs; the lime (high-energy, consumer-tech) fights the navy/gold corporate system and points at the wrong action | One action colour, one job: deepen lime one step toward the brand's gold/navy family OR commit to navy buttons with gold hover; lime reserved for actions only, always meaning "enquire/pay." Verify white-on-button contrast ≥4.5:1 (not detector-measured this pass — spec it) |
| D5 | **Carousel truncates the firm's best asset** (full-page render): Shareholders carousel shows "…le Brown" cut at the viewport edge; names/credentials clipped mid-card | The people who *are* the product are literally half-cut-off. Trust cost counted in §5 | Static 4-up grid of shareholder cards (photo, name, credentials — the `/team/` data already exists) or a paginated grid with no partial cards; on service pages, the same card component for the accountable partner |
| D6 | **Every section is a different template** (full-page render): slider hero → 3-col blog cards → photo-bg card-overlap → icon grid → carousel → footer columns | Avada section presets — nothing compounds; the eye re-learns the page five times. Consistency effect on trust counted in §5 | One section grammar: left-aligned bands, white/pale-navy rhythm, one card style, one divider treatment. The Solutions card-over-photo moment can survive as the single expressive band |
| D7 | **Type: spoken hierarchy, unmeasured scale** (renders + detector): big sans headlines render well, but dumped roles measure flat (16px body/h2/h4) and slider paragraphs are H6 | Whatever the render shows, there is no stepped scale to build on — the next editor eyeballs sizes. Outline damage in §9 | Specify the scale for the rebuild: display/H2/H3/body/small at ≥1.25 steps, sentence case, tabular numerals for phone/years; fix the H6 paragraphs to `<p>` |
| D8 | **Mobile: menu-bar + slider + overlapping chat** (412px render): logo block, purple "Menu" strip, CAAS hero, first blog card with the chat bubble covering its corner | The one floating element on mobile is a chat greeting over content; the enquiry action isn't in the flow at all. Speed compounding in §8 | Sticky bottom bar [Call] [Schedule] on service/contact pages; hero CTAs in-flow; chat stays but yields to the bar (stack above it); ≥44px targets; safe-area padding specified |
| D9 | **Interface-quality gaps measured in DOM** (Vercel guidelines on dumped source): 0 lazy-loaded images (home 21, contact 12), 19–22 scripts/page incl. legacy UA shipped twice, 4 font preloads, duplicate H1s, skipped heading levels ×4, no `:focus-visible`/reduced-motion in inline CSS (linked sheet Not verified) | CLS is controlled (dimensions present — measured good), but LCP/weight (snapshot §8) and AT outline (§9) pay for the tag/font stack | Rebuild spec: explicit dimensions (keep the current good habit), lazy below fold + priority hero only, one H1/page, no skipped levels, visible focus rings, reduced-motion respected, tag consolidation, versions stripped |

### Redesign Direction

**Concept: "The partners you actually get"** — SDK's unfair asset is 28 named professionals with verifiable credentials and industry memberships; the current site hides them behind a slider and a blog feed. The redesign puts *people + proof* in the first screen and makes the firm feel like what it is: a 35-year Minneapolis partnership that knows your industry. Explicitly **not** a generic navy CPA template (Avada already ships that), not dark/tech, not startup-lime.

| Axis | Direction |
|---|---|
| Aesthetic | Evolved-brand modernisation: keep navy/white/gold + five-square mark (use the squares as a restrained section motif — they're the one ownable brand device). Direction B (client's choice): bolder "partners, not platforms" variant — larger display type, shareholder photography leading, gold used sparingly as rule/number colour |
| Typography | One confident sans (already in the render family) at a real stepped scale (≥1.25), sentence case, tabular lining numerals for phone/credentials/years. Headline type carries proof: "Minneapolis CPAs, partner-led since 1990." |
| Layout | Left-aligned bands, white/pale-navy rhythm, no carousels with partial cards: Hero (H1 + proof line + CTA pair + partner mini-row) → Services grid → Shareholders grid (real cards) → one proof/testimonial band → News (3 cards) → Contact band |
| Colour | Navy (chrome/text), gold (accent/rules/numbers), white/pale ground. Action colour: navy button with gold focus/hover — or lime darkened into the family; either way reserved for actions and ≥4.5:1 with its label text (verify, don't assume) |
| Imagery | Real office + real people first (the SPS Tower skyline shot already exists in-page — use it), shareholder headshots reused from `/team/`, industry-page membership logos where permitted. Stock office-desk blur retire-or-keep-behind-one-hero only |
| UI / components | One kit: [Schedule a Consultation] button (single verb), navy secondary for call, partner-card component (photo/name/credentials/direct phone), badge-row component, service grid card, form with visible labels/autocomplete/inline errors/visible focus; sticky mobile bottom bar; every image dimensioned + lazy below fold |
| Hero / sections | H1 pattern: outcome + proof + place ("Audit, tax and advisory for Twin Cities businesses — partner-led since 1990"). Under CTAs: "28+ professionals · 35 years · industry-specialist shareholders." Service pages gain the partner card + uniform badge row; Contact gains named-intake + next-step copy |
| Brand feeling | "Partner-led, neighbour-accountable": steady navy corporate shell, human faces in the first scroll, gold used like a ledger rule — precise, not flashy. Success test: 5 seconds → what (CPAs for businesses), why them (people + 35 years + industries), how (consultation or call) — at 412px as well as desktop |

*Direction fitted to this business (partner-led Minneapolis CPA firm; real team assets; existing navy/gold identity); proposed from rendered evidence, not quoted as existing brand guidelines — confirm palette/type and which certification marks the firm actually holds with the client. Note the honest longevity figure: formed 1990 (35 years), not the December audit's assumed "1950s/70+ years."*

---

## Suggested next step

**Today (no rebuild needed):** ordered-list items 1–6 that are pure builder/copy work — hero CTA + H1 + proof strip, unique titles/metas, Contact microcopy, partner blocks on services (copy the industry pattern), header unification, hygiene (© year, mover chrome, UA removal). Hours-to-days; every December critical is addressed without touching the theme.

**Then pitch the rebuild:** Perf 20 / LCP 8.3 s / 3.9 MB (snapshot — re-run fresh) on the heaviest stack of the five measured sites is structural — Avada + 20 scripts + legacy tags. Sell a lightweight custom WordPress theme (mobile-first, ACF/CPT editing for the owner), two design directions to choose/tweak — (A) evolved-brand modernisation per above, (B) bolder partner-led variant — both on the same fast, conversion-structured skeleton (static hero + CTA pair, services grid, partner cards, proof band, reassured HubSpot form, sticky mobile bar).

---

## Not assessed and assumptions

- Not assessed: analytics/behaviour data (GA4/HubSpot actuals), Search Console, fresh Lighthouse/Core Web Vitals (snapshot figures from `50-wordpress-leads.xlsx` only — re-run before quoting), HubSpot form fields/validation/labels and chat response behaviour (embeds confirmed loading; not submitted/interacted this pass — field counts in this report are DOM-verified only), QuickFee payment UX, Client Access portal UX, competitor comparison, ROI modelling, technical SEO beyond titles/meta/headings observed. Linked Avada stylesheet CSS was not fetched — focus/motion items depending on it are flagged Not verified, based on dumped inline CSS.
- Evidence notes: Chrome renders + `--dump-dom` used because curl/Node fetches are refused by this host (`schannel` close / socket hang-up) — page content verified in-browser, so link/form/image/script counts are from the rendered DOM. The Impeccable detector ran on the dumped homepage: flat-type-hierarchy reflects dumped CSS roles (all 16px) while rendered headings are visibly larger — reported as a scale-spec item, not a rendered-size claim; skipped-heading H2→H6 ×4 is a literal DOM outline fact. Mobile evidence is a 412px viewport render, not a physical device. The footer email spelling (`info@sdkcpa.com` vs `info@sdkcpas.com` in render transcription) should be verified live before quoting.
- Assumptions: primary goal = consultation enquiry (form/chat) or call for prospects, portal/payment for existing clients (inferred from site structure; no first-party form exists to infer from); longevity = formed 1990 per History page ("thirty years and counting," five founders pictured) — the December audit's "since 1950s/70+ years" and "50+ team / 200+ clients" figures are **superseded** by today's dump (28 role headings on `/team/`); Google 4★/8-reviews and Perf-20 snapshot are from the owner's leads sheet (verify current values before publishing any of them); HubSpot replaces whatever form plugin the December audit saw — its field set is Not verified here.
- Superseded December findings (state honestly): "News hidden" is now partially fixed (homepage surfaces articles; News still absent from main nav); "form 6 fields" is outdated (HubSpot embed now; fields Not verified); "since 1950s/70 years, 50+ professionals" is corrected to formed-1990/28+ professionals from today's `/team/` + History dumps; "WE'VE MOVED!" as a 2024 post is now a settled move (footer carries the completed new address) — retire the chrome. Still live, re-verified today: no hero CTA, duplicate titles/H1s, zero testimonials/case proof, orphaned team (services), legacy UA, heavy stack. Original audit file left untouched.
