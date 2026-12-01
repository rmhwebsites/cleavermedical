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

## Why the full-page form, not the floating widget

Assort offers two embeds. The floating "standard" widget
(`widget/direct-scheduling-loader.js` + `AssortScheduling.init`) loads the same
`/direct/cleaver` form with `mode=widget` inside a fixed 360×110 launcher in a
bottom corner, which grows when the form posts `ASSORT_DS_RESIZE` messages.

Both bottom corners are already taken on every page: the accessibility widget
sits bottom-left and Klara's "Message us" bottom-right. A third floating button
would collide with one of them and crowd phones, and every page already links
to the full form. If the practice wants Cammy (the launcher's FAQ chat) on
every page later, add the loader to the site footer code, skip it on
`/schedule-online`, and choose a position that clears the existing widgets.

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
