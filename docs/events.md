# Welcome Night event flyers

Each campus has a dedicated landing page that shows one flyer graphic. `/events/` itself redirects to `/locations`; the flyer pages live at `/events/{slug}`.

## Quick steps

1. **Drop the flyer** into `public/images/events/` (keep the existing filename unless you also change the YAML `image` path).
2. **Edit** `src/data/events.yaml` if the slug, title, school, path, or alt text changed.

## Assigning a flyer to a campus

Source filenames (e.g. `4.png`) are **not** the campus key. Read the poster and match school copy / venue:

| Poster identifier | Campus slug | File |
|-------------------|-------------|------|
| `DUKE STUDENTS ONLY!` or `721 Broad St` | `duke` | `2026-duke-welcome-night.PNG` |
| `unc.make[new]` or `Stone Center Hitchcock Room` | `unc` | `2026-unc-welcome-night.PNG` |
| `ncsu.make[new]` or `Talley Student Union` | `nc-state` | `2026-nc-state-welcome-night.PNG` |

Replace in place so existing `/events/2026-*-welcome-night` URLs keep working.

## Manifest template

```yaml
- slug: 2026-duke-welcome-night
  title: "Duke Welcome Night 2026"
  school: duke                    # duke | unc | nc-state
  image: /images/events/2026-duke-welcome-night.PNG
  imageAlt: "Short description of the flyer for screen readers"
```

## After editing

```bash
npm run dev    # preview at http://localhost:4321/events/2026-duke-welcome-night
npm run build
```

## For AI agents

- Manifest: `src/data/events.yaml`
- Loader: `getEvents()` in `src/lib/content.ts`
- Page: `src/pages/events/[slug].astro`
- Spec: `specs/welcome-night-events.md`
