# Cleaver Dermatology — Online Scheduler (/schedule-online)

## Overview

A CMS-driven, location-first scheduling page that replaced NextPatient's
multi-widget dropdown shell in August 2026. Patients pick an office card (or a
provider, or first-available) and the booking engine loads in place. Staff
control everything through the Webflow CMS; no code edits are needed to add,
remove, or re-point a location.

**Live page:** `/schedule-online` (all domains 301 to
`www.cleaverdermatologyandaesthetics.com`)

## Architecture

The page is native Webflow: Collection List cards for locations and providers,
plus a booking view section. One HTML Embed element (`scheduler-embed.html`,
this repo) holds all scheduler CSS and JS inline:

- Hidden CMS-bound text blocks inside each collection item (`np-f-id`,
  `np-f-slug`, `np-f-phone`, `np-f-book`) carry the booking IDs. The script
  lifts them onto each card as `data-*` attributes at load.
- Pressing a card injects NextPatient's widget script
  (`nextpatient.co/p/{id}/provider-search.js`) into the booking view, fully
  reskinned to the site design system. Provider chips and bio buttons use
  `provider-locations.js` with a `{location}/{provider}` pair.
- Empty booking ID = not online bookable: the card shows a call-to-book
  message and the click is ignored.
- A MutationObserver watches the widget boot; if nothing renders in 15s (or
  the vendor script 404s) the view swaps to a branded phone fallback.
- Deep links: `?location={slug}`, `?provider={slug}`, `?first-available=1`,
  plus legacy `#npw=…&npv=…` forms that self-normalize.

## Alternate booking engines (EMBED_OVERRIDES)

v12 adds an `EMBED_OVERRIDES` map at the top of the script, keyed by Location
slug. A matching card opens that URL in an iframe in the booking view instead
of injecting NextPatient. All entry points route through it: card presses,
`?location=` deep links, and legacy hashes. The iframe path has no boot
timeout (a cross-origin frame never mutates our DOM and must not be swapped
for the phone fallback). Remove the entry to send the location back to
NextPatient.

Current pilot (October 2026):

| Location slug | Engine |
|---------------|--------|
| `dawsonville` | Assort Health — `https://schedule.assorthealth.com/direct/cleaver` |

**Assort CSP note:** Assort's `frame-ancestors` allows only
`https://www.cleaverdermatologyandaesthetics.com`. Every other domain 301s
there, so patient coverage is total, but the frame renders blank on the
webflow.io staging domain. That blank is Assort's embed gate, not a bug in
this code.

## CMS contract (Location collection `697d7865e9f428db8c193f01`)

| Field | Purpose |
|-------|---------|
| `nextpatient-location-id` | NextPatient location ID (e.g. `4358`). Empty = call to book. |
| Slug | Used for deep links and `EMBED_OVERRIDES` keys. Slugs are plain (`dawsonville`, `johns-creek`); only `roswell-ga` carries a suffix. |
| Phone Number | Per-office fallback phone. |

Providers collection `697fa4e7a0eeaba9b7aa5381`: `nextpatient-booking-id`
holds the vendor's exact `{location}/{provider}` pair (e.g. `4356/46034`);
empty hides the chip and bio button.

## NextPatient location IDs (as of 2026-10-25)

Canton 4355, Cumming 4356, Dahlonega 4357, Dawsonville 4358, Gainesville
4359, Johns Creek 4360, Lavonia 5082, Roswell 6956, Toccoa 4361. Alpharetta
4354 is retired vendor-side (404).

## Deploying scheduler changes

The embed is inline in Webflow (not served from this repo via CDN), so:

1. Edit `scheduler-embed.html` here, commit, push (this repo is the source
   of truth).
2. Replace the embed element's code with the full file: page
   `697d71a01f7600b1e5eb5e6f`, embed element
   `d871a59b-6e11-2ffb-a8e6-bfb8cda3758f` (Designer paste or Data API).
3. Publish the site (staging `webflow.io` first, then the custom domains).
   Wait ~30s and hard-reload before verifying.

Before editing, diff this file against the embed actually serving on the live
page; the two have drifted before.

## Known issues

- **First-available is broken vendor-side (found 2026-10-25):** NextPatient
  removed the `cleavermedicalgroup` practice slug, so
  `/p/cleavermedicalgroup/provider-search.js` 404s and the "First available
  appointment" link degrades to the phone fallback. Needs the replacement
  slug from NextPatient support.
- Mallory Sheehan's booking pair returns empty schedules at both her old and
  new offices (she shows "call to schedule" in the vendor's own Roswell
  widget). Her CMS booking ID is effectively dead until NextPatient opens her
  Roswell slots.
- Dr. Militello is online bookable at Roswell through the location card, but
  her bio-page "Book with" button needs her `{6956}/{provider}` pair from
  NextPatient; provider IDs are not discoverable from public widget output.

## Version history

### v12 (2026-10-25) — in this repo, not yet pasted into Webflow
- `EMBED_OVERRIDES`: per-location alternate booking engines in an iframe;
  Dawsonville piloted on Assort Health.
- `bookableVia()`/`activateLocation()` unify card clicks, deep links, and
  legacy hashes.
- Synced the file to the deployed embed (the repo copy of `annotateCards`
  had an inverted not-bookable line; production was correct).

### v11 (2026-08-11) — live
- Full rebuild as shipped: location cards, provider chips, first-available,
  reskin, fallbacks, deep links, hardened click wiring.
