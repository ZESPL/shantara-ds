# Information architecture

Back to the [website skill](SKILL.md).

The site architecture should remain simple and expandable.

Locale architecture, enabled vs planned languages, and hreflang live in the [website skill §15](SKILL.md#section-15) and `locales.js`. This file only records IA.

## Primary navigation

Recommended top-level structure:

- Naturopathy (`/en/naturopathy`: what naturopathy is and what a stay adds; website D-218)
- Programmes
- Experience
- About
- Journal (articles and Doctor Answers)
- Contact
- Make an Inquiry

The primary visitor-facing CTA is **Make an Inquiry**, including the submit button. The header and menu sheet use the short label **Enquire**. Do not use **Book a consultation**, **Enquire about a stay**, **Request a consultation** or **Send your details** as a second label for that action. See [skill-copy.md](skill-copy.md).

Do not create a mega-menu unless the number of live pages genuinely makes normal navigation difficult.

Do **not** add a **Wellness** nav item, an Ayurveda hub, geo doorways, ICP hubs, or duplicate venue URLs (`/naturopathy-centre` vs `/naturopathy-retreat`). Nav stays the families above.

## Content jobs inside existing families

OpenSEO (20 Sep 2026) clarified **how** to resource discovery and comparison. It does **not** justify new URL families. Map jobs onto what already exists:

| Job | Existing family / surface | Notes |
| --- | --- | --- |
| What Shantara is (entity) | Home + About | Lead with the positive entity sentence before atmospheric copy. HNCH / Hygiene Nature Cure Hospital relationship → **About story only**, as the one history sentence. Do not date Shantara to 2000. |
| Ayurveda vs naturopathy | One medically reviewed **article / Clinical Guide** under Journal | Required GCC/West interception path. Not a fake Ayurveda service page. Not a nav item. |
| What a residential stay is | Experience hub + FAQ | Fixes US/UK “ND clinic” misread. Not a new `/stay` family. |
| Named conditions | `/en/conditions/{slug}` only | Original clinical content; India commercial spine. Do not invent ICP-named hubs. |
| HNCH parent history | About story | One sentence. Keep the hospital out of audience framing elsewhere. |

### Condition launch inventory (status 20 Sep 2026 · Phase B + Phase C)

Ranked from **India English** (`locationCode` 2356) residential / travel-intent metrics only. Existing `/en/conditions/{slug}` candidates. Do **not** reorder ICP 01–06 from this table. Do **not** invent volumes. Countries stay unmerged.

| Publish order | Slug | India evidence (monthly volume) | Notes |
| --- | --- | --- | --- |
| 1 | `obesity` | `naturopathy for weight loss` / `weight loss naturopathy` 210; `weight loss retreat india` 140; `weight loss retreat` 110; Keralam variants 30 | Clearest residential-stay signal among the three money slugs. |
| 2 | `pcos` | `pcos treatment holistic` 480; `pcos treatment india` 30; `pcos retreat` / `pcos naturopathy` unmeasured or — | Holistic-treatment demand may be local clinic, not a Keralam stay. Publish when original content exists; do not treat 480 as proven retreat intent. |
| 3 | `diabetes` | `diabetes retreat india` 10; `diabetes naturopathy` / treatment compounds —; Phase C `diabetes reversal` / `diabetes reversal india` — | Floor-level retreat signal. Programme name Diabetes Reversal is approved; do not invent rates or guarantee copy. Resource when clinical content is ready, not because volume is high. |

**Operational India stay-intent sequence** (comparable stay compounds for pages/spend; does **not** reorder ICP 01–06 IDs): (1) ICP 01 weight/metabolic stay: strongest; (2) ICP 04 digestive stay: thin (`naturopathy for ibs` 20, `ibs retreat` 10); (3) ICP 05 / 06 floor (`men's health retreat` / `longevity retreat` 10); (4) ICP 02 pain stay: Phase C compounds —; (5) ICP 03 India stay weak vs UK spa burnout; (6) Short Health Reset: secondary; do not lead with weekend wellness. Full write-up: [`docs/icp.md`](../../docs/icp.md) §26.

Other named needs (`fatty-liver`, `back-pain`, `menopause`, and similar) remain unranked for India money-slug launch ahead of the three above. Phase C closed pain stay compounds as —; IBS stay language is thin but measured. Publish `/en/conditions/ibs` only when the content bar is met, not as a volume chase.

**Structure reference:** Prakriti Shakti–style named condition cards (homepage cards, conditions-treated listing, treatment-programmes) are a useful pattern for how condition pages sit next to programmes. Copy structure, not copy, NAP scatter, or a holistic-wellness ICP.

**Publish rule (unchanged):** a condition page only when original content, clinical perspective, relevant programme, and useful answers exist. Metrics rank which ready pages to ship first; they do not waive the content bar.

**GCC / West content jobs** (no new URL families):

- Comparison article: medically reviewed Ayurveda vs naturopathy under Journal (IN comparison cluster measurable; UAE/UK comparison seeds ~10/mo each, still resource for interception)
- Experience hub + FAQ: what a residential stay is (UK `naturopathy uk` SERP is ND college/clinic; UAE `naturopathy dubai` SERP is day clinic)
- About: entity sentence + HNCH / parent history only
- Do **not** buy UK `weight loss retreat` / `burnout retreat` or UAE `naturopathy dubai` as primary paid keywords for Shantara. Their SERPs are spa / fitness / local clinic

## Conditions

**Status (shantara.life D-203 to D-216).** There are no condition detail pages for now. Conditions are data: a `conditions` record is `name`, `slug` and `synonyms`, and each programme lists the conditions it is for, in order. They appear as static tags on the programme's catalogue row on `/en/programmes`, under the programme's Who it is for, on `/en/conditions` (a plain A to Z index with a search field, each condition linking to its primary programme; linked from the footer, not the nav), in site search and in the programme's schema (`MedicalCondition` with `possibleTreatment`). The rules below govern condition detail pages when one is built; the slug is already stable.

When condition pages are built, use locale-prefixed URLs, including English:

```text
/en/conditions
/en/conditions/diabetes
/en/conditions/obesity
/en/conditions/pcos
...
```

Do not create condition-category hub pages solely for SEO such as:

```text
/en/conditions/metabolic-lifestyle/diabetes
```

Do not create ICP-named category URLs such as `/en/conditions/weight-metabolic-health`. ICPs organise strategy and CRM; they are not a public IA layer. Canonical ICP definitions: [`docs/icp.md`](../../docs/icp.md).

Conditions may be visually grouped on `/en/conditions` without creating indexable category pages.

Create a condition page only when Shantara can provide:

- meaningful original content;
- a legitimate clinical perspective;
- a relevant programme or approach;
- useful answers to prospective guests.

Do not create dozens of thin condition pages in advance.

## Programmes

Use:

```text
/en/programmes
/en/programmes/[programme-slug]
```

Programme pages are commercially important and should explain:

- what the programme is;
- who it is intended for;
- duration/options;
- inclusions;
- clinical supervision;
- experience;
- a link to the tariff page (**never quote, invent or copy rates**; rates live only in the production Keystatic tariff);
- next step.

## Experience

Pages:

```text
/en/therapies
/en/rooms
/en/amenities-activities
/en/farm-dining
/en/a-day-at-shantara
```

The therapies page is titled **Therapies and treatments**, with two sections, **Naturopathy treatments** (the Therapies collection's prescribed treatments) and **Signature therapies**, each listing its therapies from the collection with the therapy's slug as its anchor. The tariff links to it under its inclusions and does not list the therapies itself.

Therapies and rooms each have **one page**. Do not create individual pages for a therapy or a room category. Links to a single therapy or room point to its section on that page (for example `/en/therapies#hijama`).

## Tariff

Pages:

```text
/en/tariff                ← a redirect, not a page
/en/tariff/[code]         ← one page per currency, code in lower case (/en/tariff/inr)
/en/tariff/[code]/card    ← the printable client rate card (noindex)
```

- **One page per currency.** Each entry in the production Tariffs collection gets a static page at `/en/tariff/{code}`. Each is canonical to itself, indexable and listed in the sitemap. There is no `hreflang`: the pages differ by currency, not language. Each has its own share image (its H1 and lead).
- **`/en/tariff` redirects.** It has no content and is not in the sitemap. A 302 at the edge sends the visitor to one currency's page: first the `currency` cookie when it holds a known code (the visitor's own choice always wins), then the entry whose `defaultForCountries` includes the request's country, then the default entry. The response is private and never cached (`Vary: Cookie`, `Cache-Control: private, no-store`). A static redirect to the default currency is the fallback if the edge function fails. This departs from RATE-03 (see [rates.md](search-visibility/rates.md)).
- **Every other page links to `/en/tariff`**, never to a currency page: programme pages, Rooms, Retreat policies, Booking terms, Cancellation, the footer, confirmations and messages.
- **Currency links, not a selector.** The tariff page offers a row of plain links, one per currency. A link carries `?set=1`; the edge function sets the `currency` cookie and redirects to the clean URL. No JavaScript is involved.
- **One primary action**, Make an Inquiry, with the tariff page as its lead context. No form on the tariff page, and no `ClosingCTA`.
- **The client rate card** (`/en/tariff/{code}/card`) renders from the same records in the client card's order and is printed to one PDF per currency. It is `noindex` and not in the sitemap.

## About

Pages:

```text
/en/our-story
/en/our-doctors
/en/pa-kareem
```

Medical Editorial Policy also sits under About. The former `/en/our-approach` is folded into `/en/naturopathy`, a top-level nav item (website D-219).

Accreditations and Sustainability are standing pages. Their URLs are under [Utility pages](#utility-pages).

`/en/our-doctors` lists every practising doctor with a photo, name, qualification, areas of practice and a **Make an Inquiry** button. The founder and chairman, P.A. Kareem, is not a doctor and is not listed there: he appears on Our Story, in the board, and on his own page, `/en/pa-kareem`, which lists his press, talks, videos and social posts. No doctor has a profile page (website D-223): `/en/our-doctors` is the only doctors page, and every link to a doctor is their section there (for example `/en/our-doctors#{slug}`). Do not create a doctor profile page.

Entity and parent history (including Hygiene Nature Cure Hospital / HNCH) belong here, not on condition or programme pages, and not as a hospital product pitch.

## Publishing families

Articles and Doctor Answers publish under one Journal family:

```text
/en/journal
/en/journal/2
/en/journal/[slug]
```

Traditional blog articles may continue to exist, but do not make generic blog production the center of the content strategy.

### Clinical Knowledge

- Doctor Answers
- Clinical Guides
- Evidence Notes

### Real Shantara Experience

- Guest Stories
- Clinical Journeys
- Food & Recipes

### Authority

- Doctor Talks
- Events
- Research/publications
- Media coverage
- Accreditations/milestones

## Utility pages

- Make an Inquiry (`/en/make-an-inquiry`)
- Contact (`/en/contact`)
- Hosted visits (`/en/hosted-stays`): a special page. Specified in [special-pages/hosted-stays.md](special-pages/hosted-stays.md). Indexable. Not linked from the guest journey. No kit sample.
- Frequently asked questions (`/en/faq`, grouped by category)
- Links page (`/links`): a special page for social bios and QR codes. Specified in [special-pages/links.md](special-pages/links.md). Not indexable, no locale prefix, no header or footer. No kit sample.
- Profile shortcuts (`/instagram`, `/facebook`, `/youtube`, `/linkedin`, `/whatsapp`, `/maps`): redirects to Shantara's profiles, not pages ([REDIR-06](search-visibility/redirects.md)).

The pages below are top-level. Each one is published only at its locale-prefixed URL, for example `/en/house-rules`. An unprefixed path is not a route. Do not add them to the five-item header. Footer linking is [PAGE-08](search-visibility/pages.md).

Each of these pages shows a **Last updated** date (the date its text last changed, not the deploy date) and a contact for questions. The contact is the public email and phone on the site record. Do not invent a second address.

Do not invent the text. A page with no fact source below stays unpublished until Shantara supplies it. Guest and policy pages use the page type `policy`. Accreditations and Sustainability use `about`.

**For guests**

1. Admission Criteria (`/en/admission-criteria`). Facts: handbook §5, written for a guest.
2. House Rules (`/en/house-rules`). Facts: handbook §13, except cancellation, which stays on the cancellation page.
3. Guest Rights and Responsibilities (`/en/guest-rights`). The page says guests.
4. Feedback and Complaints (`/en/feedback-and-complaints`).
5. Accessibility (`/en/accessibility`). This is the public page. The website standard stays in [search-visibility/accessibility.md](search-visibility/accessibility.md). Do not paste those rules here, and do not state what the property can accommodate until that is confirmed.

**Policies**

6. Booking terms and conditions (`/en/booking-terms`). The contract for a reservation. It incorporates the cancellation and refund policy, the tariff page, and the retreat policies and house rules. There is no separate general terms page. Footer label: "Booking terms and conditions".
7. Cancellation and Refund Policy (`/en/cancellation`; footer label "Cancellation policy"). Its refund schedule and postponement terms render from the Tariff terms record the tariff pages also read, so the page and the tariff cannot disagree. It forms part of the booking terms.
8. Privacy Policy (`/en/privacy-policy`). This is the public notice of what the website collects and why, including the consultation form, Ask the Doctor, the hosted-visits form, and analytics. The text is supplied by Shantara in `copy/en/policies/privacy-policy.md`. Handbook §8 is staff guidance and is not a source for this page. The page stays unpublished until that public text exists.
9. Ethics Policy (`/en/ethics`).
10. Diversity and Inclusion (`/en/diversity`).

**About Shantara**

11. Accreditations and Certifications (`/en/accreditations`). Publish only a credential Shantara can show.
12. Sustainability (`/en/sustainability`).

The booking confirmation, and the tariff letter or email, each link to the booking terms and conditions. They do not restate that contract. They may also link to the Cancellation and Refund Policy, which the booking terms incorporate.

Earlier planned paths redirect: `/en/resident-policies` to `/en/house-rules`, and `/en/terms` and `/en/terms-of-service` to `/en/booking-terms`.

## Page types

A page may be classified as:

- home
- condition
- programme
- experience
- doctor
- about
- article
- contact
- consultation
- policy

This classification may control CMS organization, schema, analytics context, breadcrumbs, search indexing behavior, and editorial requirements.

It must **not** force a fixed page layout.

## URL principles

Use short, stable, human-readable URLs.

Prefer:

```text
/en/conditions/diabetes
/en/programmes/weight-management
```

Every language uses the same families under its prefix (`/ar/conditions/diabetes` when that page is published). Root `/` is the English home; `/en` 301s to it, so the two are never duplicates. Until localized slugs exist, English slugs may be reused under another prefix. Identity is the internal ID, not the slug.

Avoid unnecessary hierarchy and keyword repetition.

Do not create multiple pages targeting trivial keyword variations.

When URLs or brand naming change:

- use permanent redirects where appropriate;
- do not leave duplicate indexable legacy URLs;
- preserve inbound equity.

Do not guess legacy URL mappings. Inspect the actual existing site before migration.

## Internal linking

Create meaningful relationships:

- Programme → Condition (the programme's ordered `conditions` list; shown as text until condition pages exist)
- Condition → relevant Programme (generated from that list when a condition page exists)
- Programme → Therapy
- Clinical Guide → Condition/Programme
- Doctor Answer → deeper Guide
- Article → relevant core page

Links are stored once, in `related_pages`, and the reverse direction is generated (see [skill-content.md](skill-content.md#shared-fields)). Content records carry no ICP IDs.

Do not insert links solely for keyword density.

## Kit samples

The Website Kit shows **one thin sample per family**, not every URL above.

| Skill URL family | Kit sample |
| --- | --- |
| `/en` | `HomeScreen.js` |
| `/en/programmes` | `ProgrammesScreen.js` |
| `/en/conditions` | `ConditionsScreen.js` |
| `/en/programmes/[slug]` | `ProgrammeScreen.js` (Advanced Detox & Cellular Cleansing) |
| Experience hub | `ExperienceScreen.js` |
| About hub | `AboutScreen.js` |
| Journal listing | `JournalScreen.js` |
| `/en/contact` | `ContactScreen.js` |
| `/en/make-an-inquiry` | `ConsultationScreen.js` |
| `/en/tariff/[code]` (one per currency; `/en/tariff` redirects) | `TariffScreen.js` |

The kit maps those families to hash routes (`#/en/`, `#/en/programmes`). Production uses the real prefixed paths. Navigation labels come from the locale dictionary. Do not hard-code English in reusable nav. Footer contact data (phone, email, place) is globally stable; only the labels translate. Breadcrumb URLs stay in the current locale.

Do not expand the kit into the full production sitemap.
