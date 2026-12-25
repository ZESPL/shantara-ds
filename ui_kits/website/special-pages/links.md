# Links page

Back to [Special pages](../special-pages.md).

One page of links for social bios and QR codes, in place of a third-party link-in-bio service. Its reader arrives from Instagram, Facebook, YouTube, WhatsApp Business or a printed QR code, on a phone, and wants one tap to the next step. Adopted from the website's D-317, D-318 and D-319, 25 December 2026.

## Publishing

- URL: `/links`, at the domain root with no locale prefix, so the address in a bio or on print never changes ([LANG-01](../search-visibility/languages.md)). It renders in the default locale. `/en/links` 301s to it.
- Canonical: `https://shantara.life/links`. No `hreflang`.
- `robots` is `noindex`. No structured data. Not in the sitemap. Every link repeats a page Google already has.
- The document title is the home page's title. The share title and line are the site name and the site introduction.
- Page type: `links`.
- Do not link it from the navigation, the footer, or any guest page. There is no kit sample and no mockup.
- Placement is tracked with UTM tags on the address, for example `?utm_source=qr&utm_medium=print&utm_campaign=reception`.

## A page of its own

The page reads like a link-in-bio service, not like a site page.

- No header, footer or back-to-top control.
- No consent banner. A visitor who has made no choice stays without consent on this page: OpenPanel counts the visit, and GA4, Google Ads and the Meta Pixel stay off ([skill-technical.md › Consent](../skill-technical.md)). The banner shows on the next page the visitor opens.
- Ground: the home photograph, fixed, under a Himalaya scrim that is light at the top and deeper at the foot and never solid, so the photograph shows through the whole page.
- One centred column, at most 30rem wide. Without the stories it fits a 390 × 664 phone screen; with them a smaller phone scrolls a little.

## Order

1. The cream wordmark, as the `h1`, linking to the home page. The wordmark alone, never with the flower.
2. The place line: locality and region from the site record ("Kozhikode, Keralam").
3. The social profiles from the site record, as round icon links that open in a new tab. Each sends `contact_click` with the platform as `contact_method`.
4. Photo stories (below).
5. One featured link: a small thumbnail, an eyebrow and a title clamped to two lines. It is the editor's choice (a label and a link in the `links` record) and otherwise the newest Journal article under "New in the Journal".
6. Make an Enquiry, the one primary button. It sends `consultation_cta_click`.
7. Secondary buttons, in this order: Programmes; Rates and inclusions; A day at the retreat; Explore the website (the home page).
8. A quiet text line: Call, Chat (WhatsApp) and Maps (Google Maps), each with its icon. Each sends `contact_click`.

Labels come from the footer and call-to-action strings already in the locale dictionary. Do not add rates, programme lists or body copy.

## Photo stories

A row of stories, as social apps show them. This is the one place a photograph is round ([skill-images.md](../skill-images.md)).

- Covers: 4rem circles with a gold ring and a one- or two-word title below, in a row that scrolls sideways and runs to the screen edge. The cover is the story's first photograph.
- A cover opens a full-screen viewer: a native `<dialog>`, the whole screen on a phone and a centred 9:16 column on a wider screen, on Pine Tree.
- In the viewer:
  - a tap on the right half shows the next photograph, and on the left half the one before;
  - one bar per photograph fills over five seconds, then the next photograph or story follows, and the viewer closes after the last;
  - press and hold pauses;
  - the arrow keys move and Escape closes, and focus returns to the cover;
  - with reduced motion nothing advances alone.
- The viewer shows photographs only: the story title, the bars and a close button. No button to another page, as the links sit on the page behind it. No video.
- Each photograph has its own alt text. Only the open story's photographs load.
- Opening a story sends `story_open` with the story title as `content_name`.

### Editing

Stories are edited in the Keystatic `links` record, under "Photo stories": a title (at most 18 characters) and one to eight photographs, each with a description. Tall (portrait) photographs work best, as the viewer crops to 9:16. Removing every story hides the row.

## Profile shortcuts

Six short addresses forward to Shantara's profiles, for print, signage and speech: `/instagram`, `/facebook`, `/youtube`, `/linkedin`, `/whatsapp` and `/maps`. They are redirects, not pages ([REDIR-06](../search-visibility/redirects.md)). Adopted from the website's D-316.
