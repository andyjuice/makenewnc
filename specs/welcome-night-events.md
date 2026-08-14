# Welcome Night event landing pages

## Problem statement

Fall 2026 Welcome Night needs a shareable URL per campus that shows the current flyer. The index `/events/` already redirects to `/locations` (campus schedule lives there). These pages are flyer-only destinations, not a general events calendar.

## Goals

- One static page per campus flyer (`/events/{slug}`)
- Editors replace the PNG in `public/images/events/` and list it in `src/data/events.yaml`
- Campus assignment comes from **text on the poster**, not from a numbered export filename
- Existing slugs stay stable so shared links do not break when the graphic is refreshed

## Non-goals

- An `/events` index or listing
- Ticketing, RSVP, or calendar feeds
- Recurring Friday/Sunday gathering pages (those remain on `/locations/{slug}`)

## User-facing behavior

1. Visiting `/events/2026-duke-welcome-night` (and UNC / NC State counterparts) shows the matching in/out flyer inside the site chrome.
2. `/events/` continues to redirect to `/locations`.
3. Alt text describes the flyer’s school, date/time, venue, and incentive so the page is usable without seeing the image.

## System constraints

- Fully static Astro build; flyers are files under `public/images/events/`
- `school` must be one of `duke`, `unc`, `nc-state` (matches campus color keys)
- Flyer filenames currently use `.PNG` because that is what the first publish used; keep the extension unless YAML is updated in the same change

## Edge cases

- Missing image file → browser broken-image UI (no build-time file check)
- Empty `events.yaml` → no event routes generated
- A new graphic whose school text does not match the file it would overwrite → do not guess from zip order; read the poster

## Open questions

- None
