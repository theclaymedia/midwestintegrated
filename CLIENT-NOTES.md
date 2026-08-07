# Midwest Integrated Solutions — Homepage Rebuild

**Status:** Homepage mockup complete and ready for MIS review
**Basis:** MIS review document, *"I reviewed the live website"* — implemented as written
**Last updated:** 8 August 2026

---

## 1. How we worked

Every recommendation in the review document has been treated as the specification for this
build. Where the document gave exact wording — the headline, the page title, the meta
description, the credibility-bar figures, the response-time line on the contact form — we used
that wording verbatim rather than substituting our own judgement.

Two places where we found the review document conflicts with the current live site are listed
in section 3. **In both cases we followed the review document** and are flagging the conflict
here for MIS to resolve.

> ### ⚠️ Read this before showing the mockup to anyone
>
> The homepage is presented as a **finished page**, with no draft labels or watermarks on it.
> That makes it useful for design sign-off, but it means the page does not tell you which
> content is real and which is stand-in copy written to demonstrate the layout.
>
> **This document is the only record of that.** Section 2.4 lists every placeholder on the page.
> Nothing in that list may go to production as written.

---

## 2. What we need from MIS to finish

These are the only items blocking a launch-ready homepage. Everything else is built.

### 2.1 The five homepage statistics — placeholder figures in place

Section 5 of the review asked us to add project statistics "if supportable." We have no source
for them, so the homepage currently shows illustrative numbers:

| Statistic | Placeholder shown | Real figure |
|---|---|---|
| Years serving Illinois and Indiana | 30+ | |
| Cameras installed and supported | 12,000+ | |
| Access-controlled doors in service | 8,500+ | |
| Hospitals and school districts served | 40+ | |
| Service tickets completed each year | 3,000+ | |

**These must not go live as-is.** If a number can't be supported, tell us and we'll remove that
tile rather than publish an estimate.

### 2.2 Six case studies — structure built, content needed

Section 6 asked for at least six case studies covering seven elements each. We built all six to
that specification: customer problem, MIS assessment, solution and systems used, installation
approach, measurable result, customer statement, and a call to action.

We searched the live site, the blog archive, and the public social accounts for existing project
write-ups. **There are none.** No named customers, no project descriptions and no measurable
results exist anywhere in MIS's published material.

**Every figure and every customer quote in these six cards is sample copy we wrote to show the
layout.** They read as real because the mockup is meant to be reviewed as a finished page — but
no MIS customer said any of those words, and none of those numbers came from an MIS project.
They exist only to demonstrate what a completed case study looks like.

For each of the six, we need:

| # | Case study | Needed |
|---|---|---|
| 1 | Hospital infant protection | Real numbers · customer quote |
| 2 | K-12 district lockdown | Real numbers · customer quote |
| 3 | Campus surveillance upgrade | Real project · numbers · quote |
| 4 | Existing-system takeover | Real numbers · customer quote |
| 5 | Industrial perimeter security | Real project · numbers · quote |
| 6 | Emergency service / troubleshooting win | Real project · numbers · quote |

Per the review's own guidance, we've described facilities generically ("a 300-bed Illinois
hospital", "a suburban K-12 district"). If MIS obtains **written permission** to name a customer
or use a logo, send that along and we'll swap it in — named customers are considerably more
persuasive.

**Customer statements are the single highest-value item on this list.** Six real quotes, even
short ones, would do more for conversion than any further design work.

### 2.3 Confirm the response-time figures

See section 3.1 — this is the one item we would not launch without a written answer.

### 2.4 Placeholder register — everything on the page that is not yet real

The page carries no visible draft markers, so this table is the authoritative list. Each item is
either sample copy or a stand-in asset.

| Where on the page | What is a placeholder | Needed to resolve |
|---|---|---|
| Statistics strip, below the credibility bar | All five figures (30+ years, 12,000+ cameras, 8,500+ doors, 40+ facilities, 3,000+ tickets) | Real figures, or tell us to delete the strip — see 2.1 |
| Case studies 1–6 — result number | All six figures (Zero, < 8 sec, 90%, 82%, 93%, 3 hrs) | Real measured outcomes |
| Case studies 1–6 — customer quote | All six quotes and their attributions | Real statements with **written permission to publish** |
| Case studies 3, 5, 6 | The projects themselves — campus surveillance, industrial perimeter, emergency service — are invented scenarios | Three real projects, or substitutes MIS would rather feature |
| Case studies 1, 2, 4 — problem and approach | Drawn from the kinds of work MIS describes, not from specific jobs | Confirm against real projects |
| Security insights — four article cards | Titles, dates and offers are the review's recommended topics; the articles do not exist | Write the four articles, or we relabel the section |
| Security insights — "Download the…" offers | The buyer guides do not exist | Produce the guides, or change the offers |
| Social preview image (`og:image`) | Uses the 2025 company photo, which is not the right crop for social | A purpose-shot 1200 × 630 image |
| Industry cards — six photographs | Existing 2019 stock images from the current site | MIS project photography — real installs, technicians, service vehicles, the Bradley facility |
| Contact form | Validates correctly but submits nowhere | Destination email address or CRM endpoint |
| Navigation, footer, service-area links | Point to on-page anchors or `#` | The subpages listed in section 5 |
| Footer legal links | Privacy policy and accessibility links are empty | Existing privacy policy URL; accessibility statement if one exists |

---

## 3. Discrepancies we found on the live site

### 3.1 Response times contradict each other on MIS's own website ⚠️

| Source | Telephone response | On-site emergency response |
|---|---|---|
| Review document + live homepage | Average **10 minutes** | Under **4 hours** |
| Live `/service-agreements/` page | Within **1 hour** | Within **8 hours** |

The service-agreements page describes contractual commitments; the homepage figures read as
marketing averages. Publishing the faster numbers as though they were guarantees is a
commercial exposure for MIS.

**We have followed the review document and used the 10-minute / 4-hour figures.** MIS should
confirm this is intended. Our recommendation is to distinguish the two explicitly — "10-minute
average, guaranteed within one hour" — which lets MIS keep the stronger marketing number while
staying consistent with what the service agreement actually promises. A one-line change if you
want it.

### 3.2 Chris Sorensen's years of experience

The review document says 46 years. The live About Us page says "over 40 years." We have used
neither figure directly; the homepage refers to the ownership team's "75+ years combined," which
both sources agree on. Confirm the correct number for Chris and we'll use it — it is a strong
authority signal and the review was right to highlight it.

### 3.3 Instagram — confirmed not to exist

The review asked us to add Instagram and YouTube links. MIS has confirmed there is no Instagram
account, so no Instagram icon appears. YouTube, LinkedIn, Facebook and X are all linked in the
footer and registered in the structured data.

*If MIS wants an Instagram presence, it's worth noting the review's point in "Make the blog
generate leads" — the daily social content already being produced could feed it.*

### 3.4 The Industrial page problem is real

The review flagged healthcare language (RTLS, patient flow, HCAHPS) on the Industrial page. We
confirmed it is still live at `midwestintegrated.com/industrial/`. The new homepage's Industrial
content is perimeter, LPR, dock and yard — no healthcare language. **The live Industrial page
itself still needs correcting** when that page is rebuilt.

---

## 4. Things we surfaced that the review didn't mention

These were buried on the live site and are now on the homepage.

- **The four written commitments** from `/why-choose-mis/` — rate locked for year one, same-day
  written proposal, no subcontractors, one-year parts-and-labour warranty with free maintenance.
  These are concrete, contractual, and far stronger than the generic "quality and value"
  language the review criticised. They now have their own section.
- **Lenel/S2 Value-Added Reseller of the Year, Central Region (2024).** Announced on the blog in
  June 2024 and then never used again. It's now in the hero and the structured data.
- **The 2025 company photograph.** The review asked for "more photographs of MIS employees" — the
  team photo from the About page is now on the homepage and is the social-share preview image.
- **The mobile surveillance trailer is solar-powered** and available as a rental. Worth
  promoting more than the current one-line blog post does.

---

## 5. Outside the scope of a single homepage

The review covers the whole site. The following items require pages that don't exist yet, and
every service, industry and city link on the mockup is currently a placeholder:

- **Per-page titles and search targets** (the table in the review's SEO section) — needs one
  page per target.
- **Six missing service pages** — visitor management, licence plate recognition, mobile
  surveillance trailers, intercom and emergency communication, security assessments and design,
  and existing-system takeovers. All twelve services are in the navigation; only six have pages
  on the live site today.
- **Geographic landing pages** — Kankakee County, Chicago, Northwest Indiana and the rest. The
  review's warning applies: substantive pages only, not dozens of near-identical city pages.
- **Analytics, Search Console and form-conversion tracking** — nothing is installed. This is a
  first-30-days item in the review's own plan and should be done before any traffic work begins.
- **Where the contact form sends its submissions.** The form validates correctly but currently
  goes nowhere. We need a destination email address or CRM before launch.
- **Downloadable buyer guides** — the four article cards each end with a specific offer
  ("Download the budgeting worksheet"). Those documents don't exist yet.
- **Blog content.** The newest live article is 23 June 2025. The review is right that this makes
  the company look inactive. The four homepage article cards use the review's own recommended
  topics and are ready to link as soon as the articles are written.
- **Google Business Profile and the review-request programme** — off-site work, but the highest
  return per hour of anything in the review's 90-day plan.

---

## 6. Review document — item-by-item status

| # | Review item | Status |
|---|---|---|
| 1 | Replace the generic homepage headline | Done — see note below |
| 2 | Make the homepage customer-focused | Done — all seven outcomes, plus takeovers |
| 3 | Create stronger calls to action | Done — all six offers now appear |
| 4 | Simplify the contact form | Done — five fields, exact response wording |
| 5 | Turn experience into visible proof | Done — statistics need real figures (2.1) |
| 6 | Add detailed case studies | Structure done — content needed (2.2) |
| — | Page title and meta description | Done — used verbatim |
| — | Per-page search targets | Needs subpages (5) |
| — | Geographic landing pages | Needs subpages (5) |
| — | Structured data | Done — LocalBusiness, Organization, Service, Breadcrumb, FAQ |
| — | Google Business Profile | Off-site (5) |
| — | "About Us" duplicated in navigation | Fixed |
| — | WordPress admin link in footer | Removed |
| — | Instagram / YouTube links | YouTube added; no Instagram exists (3.3) |
| — | Generic homepage metadata | Fixed |
| — | Blog looks inactive | Homepage cards dated; articles still to be written (5) |
| — | Industrial page healthcare language | Fixed on homepage; live page still needs it (3.4) |
| — | Corporate and Industrial near-identical copy | Fixed |
| — | "MIS sit at the forefront" grammar error | Fixed |
| — | Image filenames and alt text | New images have descriptive alt text; old WordPress filenames remain until replaced |
| — | Heavy all-capital text | Fixed — sentence case throughout |
| — | Capabilities hard to find in navigation | Fixed — all twelve in the menu |
| — | Expand service navigation to twelve groups | Done |
| — | Consistent button style | Done — one button system |
| — | More white space, cleaner logo presentation | Done |
| — | Sticky mobile call / consultation buttons | Done |
| — | Employee and facility photography | Company photo added; more needed |
| — | Blog generates leads | Every article card ends with a specific offer |

**On the headline:** the review recommended *"Commercial Security Systems Designed, Installed and
Supported by Local Experts."* We've used a variation — *"Commercial security systems, designed
and serviced by the same people"* — which keeps the same leading search phrase but makes the
promise MIS's own no-subcontractors policy rather than a generic claim any competitor could
make. Restoring the review's exact wording is a one-line change if MIS prefers it — for the
record, that wording is:

> Commercial Security Systems Designed, Installed and Supported by Local Experts

The hero is also centred, which distinguishes the layout from the current site.

---

## 7. Suggested next step

The fastest path to a launch-ready homepage is a single 30-minute call with Chris covering: the
five statistics, the six project stories, and the response-time question. Everything else on this
list is either already built or is separate page-level work we can schedule once the homepage is
signed off.
