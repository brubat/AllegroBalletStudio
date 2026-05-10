# Allegro Ballet Studio

Static landing site for Allegro Ballet Studio (Las Arenas, Getxo) — recreated from
the Claude Design handoff bundle. Two design directions are served from the same
Vercel project so the studio owner can compare them at one URL.

## Routes

| Path | File | Notes |
|------|------|-------|
| `/`  | `index.html`     | **Production direction (V2)** — modern editorial look. Fraunces serif + Inter, scroll reveals, cursor spotlight, magnetic CTAs, cinematic hero photo. |
| `/v1` | `v1/index.html` | **Original direction (V1)** — first design pass. Material-you feel, peach accent, Rubik type. Marked `noindex`. |

A small "Ver V1 →" pill in the top utility bar of `/` links across to the
preview, and the V1 page links back with "Volver a la versión actual (V2)".

## Stack

- Pure static HTML/CSS/JS — no build step.
- Google Fonts loaded over `preconnect`.
- Imagery sourced from Unsplash placeholder URLs (swap before launch).
- All copy in Spanish.

## Deploy (Vercel)

This folder is the project root. Vercel auto-detects it as a static site and
serves files from disk; no `vercel.json` rewrites are required because the
`/v1` route resolves to `v1/index.html` natively.

```
vercel link        # one-time, link to the AllegroBalletStudio project
vercel             # preview deploy
vercel --prod      # production deploy
```

## Source

Generated from the design handoff at
`Allegro Ballet Studio v2.html` (production) and `Allegro Ballet Studio.html`
(V1 preview). The interactive Tweaks panels from the design tool have been
stripped; the warm/normal palette and motion defaults are baked in.
