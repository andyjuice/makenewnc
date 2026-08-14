# Welcome Night in/out flyer refresh (Aug 2026)

**Date:** 2026-08-14
**Status:** Accepted

## Decision

Replace the three Welcome Night flyers in place (`public/images/events/2026-{duke,unc,nc-state}-welcome-night.PNG`). Map each source graphic to a campus by reading school copy on the poster, not by zip filename.

## Context

New in/out posters arrived as `4.png` / `5.png` / `6.png`. The live pages already use campus-named files and stable slugs (`/events/2026-duke-welcome-night`, etc.). Duke’s time on the new poster is 5pm (was 4:30pm); UNC and NC State keep 6:30pm. Side banners (`DUKE STUDENTS ONLY!` / `COLLEGE STUDENTS ONLY!`) are part of the new art.

## Alternatives considered

1. **Trust zip numbering** (`4`→Duke, `5`→UNC, `6`→NC State as a rule) — coincidentally true this time, but numbering is an export artifact.
2. **New filenames / slugs** — breaks links already pointed at the 2026 Welcome Night URLs.
3. **Redesign or correct poster typos in code** — out of scope; the provided art is canonical.

## Tradeoffs

| Gain | Cost |
|------|------|
| Shared URLs keep working | Old 4:30pm Duke time is gone from the graphic |
| Mapping is checkable from the image itself | Editors must open the poster, not rely on `4.png` |
| Alt text now includes date/venue/incentive | Alt must be updated whenever flyer copy changes |

## Final rationale

The posters already identify the school. Replace-in-place is the lowest-risk update for pages whose only job is to show that graphic.
