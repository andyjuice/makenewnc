# Welcome Night event pages architecture

## Overview

```
public/images/events/*.PNG  ──┐
src/data/events.yaml        ──┼──► getEvents() ──► src/pages/events/[slug].astro
                              │     (build time)         (one static HTML page per event)
```

`/events/` is **not** an index. `astro.config.mjs` redirects it to `/locations` because weekly gathering info is campus-scoped. The `[slug]` routes exist only so a flyer can be shared as its own URL.

## Data flow

1. **Build time:** `getEvents()` reads `events.yaml`.
2. **Static paths:** `src/pages/events/[slug].astro` emits one page per YAML entry.
3. **Render:** the page is a single `<img>` with `event.image` / `event.imageAlt`. No client JS.

## Component responsibilities

| Module | Role |
|--------|------|
| `src/data/events.yaml` | Manifest: slug, title, school, image path, alt |
| `src/lib/content.ts` `getEvents()` | YAML load + `Event` type |
| `src/pages/events/[slug].astro` | Flyer page |
| `public/images/events/` | Binary assets |

## State management

None. The flyer is a static image. There is no RSVP or date logic in code — date/time live **on the graphic**.

## Why replace-in-place vs new files

**Chosen:** overwrite `2026-{campus}-welcome-night.PNG` and keep the same slugs.

**Alternatives considered:**

- *New filename per revision* (`…-v2.png`) — requires YAML + URL changes; breaks already-shared links.
- *Map zip order (`4.png`, `5.png`, `6.png`) to campuses* — export numbers are not campus identifiers and will drift.

**Rationale:** the poster already names the school (`DUKE STUDENTS ONLY!`, `unc.make[new]`, `ncsu.make[new]`). That is the stable mapping. Keeping slugs stable is the point of these landing pages.

## Dependencies

- `js-yaml` (existing) for the manifest
- Site layout (`Site.astro`) for header/nav/theme

## Dependents

- Shared Welcome Night URLs
- `docs/events.md` — editor guide
- `AGENTS.md` — content table
