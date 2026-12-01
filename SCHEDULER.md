# Cleaver Dermatology — Online Scheduler (/schedule-online)

## Overview

Since 2026-11-30 the scheduling page embeds Assort Health's full-page Direct
Scheduling form. NextPatient is retired from the site.

**Live page:** `/schedule-online` (all domains 301 to
`www.cleaverdermatologyandaesthetics.com`)

## What is live

- `/schedule-online`: the existing "Schedule Online" hero, then the section
  "Schedule Online Embed" > padding-global > container-large >
  padding-section-large > one Code Embed holding the iframe line from
  `scheduler-embed.html`.
- Every page on the site (311 in the sitemap) links to `/schedule-online` from
  the nav "Schedule Online" button, so the form is one click from anywhere.
- Provider bio pages keep the template's own "Schedule Online" button and phone
  line. The NextPatient "Book with {name}" button, its script embed, and the
  hidden `np-f-book`/`np-f-slug` fields were removed.

## "Chat with Cammy" launcher (every page, bottom-right)

Since 2026-11-30 every page except `/schedule-online` has a "Chat with Cammy"
button in the bottom-right corner, replacing the Klara "Message us" widget. The
code is the Webflow Footer code field, mirrored verbatim in
`site-footer-code.html` (the accessibility widget, bottom-left, shares that
field). The first commit of that file is the pre-change version with Klara.

Assort's floating "standard" widget (`widget/direct-scheduling-loader.js` +
`AssortScheduling.init`) loads the same `/direct/cleaver` form with
`mode=widget` in a fixed bottom-corner iframe that resizes from
`ASSORT_DS_RESIZE` messages. Used as shipped it has four problems on this site:

- While closed, its frame stays 360×260 (sized for a greeting bubble), and the
  transparent part swallows clicks on the page beneath it: on a 375px phone that
  is the bottom third of the screen, including the footer's legal links.
- Its chat panel is a fixed 520px wide, so on phones the left side is cut off.
- While its "Before you start" consent card is showing, the panel's own
  collapse control is disabled and Escape does nothing, so a visitor who
  doesn't accept can't close it.
- Clipping the frame instead leaves hard-edged shadow artifacts from the
  greeting bubble.

So the site shows its own launcher, styled to match Assort's button exactly
(200×60 pill, `#2563eb`, Inter 16/500, Assort's white mark, same shadow, 16px
from the right and 20px from the bottom):

- **Desktop and tablet (560px and wider):** the Assort frame loads hidden.
  Clicking the pill calls the loader's public `open()`; on its `opened` event
  the frame is shown, raised 76px, and the pill turns into a round × that calls
  `close()`. On `closed` the frame hides and the pill returns. `close()` works
  even while the consent card is up.
- **Phones (559px and narrower):** the pill is a link to `/schedule-online`,
  where the full-page form runs the same assistant at full width. Phones never
  load Assort's widget app.
- **Fallbacks:** the pill is always a real link, so if Assort's script fails or
  isn't ready the click opens `/schedule-online`; if the panel hasn't opened 2.5s
  after a click, the page goes there too.
- `zIndex: 998` keeps Cammy under the cookie-consent popup (999) and Webflow
  lightboxes (2000) and above page content.
- No Subresource Integrity on the loader on purpose: it is an unversioned URL
  Assort updates in step with their app, and a pinned hash would block the
  launcher after their first update.

Worth asking Assort for: a phone-friendly panel, a close control on the consent
card, a closed-state frame sized to the button, and Cleaver's brand color.

## Embed details

- `src` is Assort's snippet URL, `https://schedule.assorthealth.com/direct/cleaver`.
- Additions over Assort's snippet: a `title` for screen readers;
  `allow="geolocation"` (Assort's own loader sets it because the embedded FAQ
  chat uses location, and cross-origin frames don't inherit the permission);
  `height:100dvh` after the `100vh` fallback so mobile browser bars don't cut it
  off; `min-height:640px`; and a 1px `#eee` border with a `1.25rem` radius to
  match the site's cards.
- Assort's CSP `frame-ancestors` allows only
  `https://www.cleaverdermatologyandaesthetics.com`. Patients always land there,
  but the webflow.io staging domain and the Designer canvas show a blank frame
  by design.
- URL parameters the app reads: `mode`, `embed`, `label`, `primaryColor`,
  `location`. `primaryColor` (`#RRGGBB`) only takes effect in widget mode; the
  full-page form stays Assort's default blue `#2563eb`. Cleaver's brand blue
  (`#165b91`) would have to be set by Assort in the account settings.
  `location` looks up an Assort location by an ID we don't have; unused.

## Deploying changes

1. Edit `scheduler-embed.html`, commit, push (this repo is the source of truth).
2. Designer → page `/schedule-online` (`697d71a01f7600b1e5eb5e6f`) → select the
   Code Embed → Settings → Edit code → replace everything with the iframe line →
   Save & Close. From an automated browser, don't type HTML into the editor:
   Webflow's code editor is CodeMirror 6 and its auto-close handlers corrupt
   typed tags. Set the document directly instead:
   `document.querySelector('.cm-editor .cm-content').cmTile.view.dispatch({changes: {from: 0, to: view.state.doc.length, insert: code}})`.
3. Publish to staging only, diff staging against production (next section),
   then publish production.

## Publishing safely

A publish pushes every pending change on the site, including other people's.
Before a production publish, publish to the webflow.io domain alone and diff
every sitemap page between staging and production. Expect noise that is not a
content change:

- `sizes=` attributes on responsive images are recomputed on each publish.
- Several collection lists sort on fields where many items tie (most items
  share the same created/modified stamps from bulk imports), so each publish
  picks a different order or subset: the navbar Aesthetics dropdown (8 of 34
  treatments, on every page), the blog featured slot, and the clinical
  research grid.

Strip `sizes=` and compare those lists as sets before deciding a difference is
real.

## Retired: NextPatient (2026-08-11 to 2026-11-30)

- The v11/v12 injector, location cards, provider chips, and first-available
  flow live in git history (commit `aa0877e` has v12 complete) and in the
  Webflow backup "Before Assort Health cutover…" (2026-11-30 10:26 pm).
- CMS fields `Location.nextpatient-location-id` and
  `Providers.nextpatient-booking-id` still exist and are unused.
- Classes from the old UI (`np-loc-grid`, `np-chip`, `np-f-*`) are now unused in
  the Style Manager. Its "Clean up" would remove them, but it also removes every
  other unused class on the site.

## Version history

### Site footer: Cammy launcher (2026-11-30, late) — live
- Klara "Message us" widget removed from the site footer code; "Chat with
  Cammy" launcher added on every page but `/schedule-online` (see the launcher
  section above). Accessibility widget unchanged.

### v13 (2026-11-30) — live
- NextPatient removed site-wide; Assort Health full-page form on
  `/schedule-online`; provider pages back to their original "Schedule Online"
  button.

### v12 (2026-10-25)
- `EMBED_OVERRIDES`: Dawsonville piloted on Assort in an iframe; everything else
  on NextPatient.

### v11 (2026-08-11)
- CMS-driven NextPatient rebuild: location cards, provider chips,
  first-available, reskin, fallbacks, deep links.
