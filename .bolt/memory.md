# Project memory

## Product intent & audience

- Prank/entertainment app: Turkish-language static web app with a menu screen ("DESEN AKADEMİ HACK İNDİR" green button) that triggers a full-screen horror/scare screen.
- Delivered as a user-provided zip of prebuilt files; no prior codebase existed.

## Brand personality & voice

- Turkish UI copy; playful "prank" tone on the surface, horror-themed payoff.

## Visual design & UX direction

- Two states: menu screen (green button) → full-screen scare screen with glitch (color-shift) effect.
- Scare screen: a single large "HACKLENDİN" text element (does NOT multiply) that bounces around the screen DVD-logo / "You are an idiot" style, bouncing off edges, changing speed and color on each bounce (red, green, yellow, cyan, pink, white cycling).
- User explicitly rejected earlier multiplying/duplicating elements — keep to one bouncing element.
- Sound plays on entering scare screen; autoplay restrictions handled with an on-screen "DOKUN" (tap) fallback hint.
- Must work on both mobile and desktop.
- PWA scaffolding: manifest, icons (incl. 512), service worker for offline use.

## Decisions, constraints & rationale

- Source of truth is the user's zip: `index.html`, 8 audio files, one photo, icons, manifest, service worker.
- Added package definition + Vite config for preview/build; no `publicDir: false` (caused missing assets in build).
- Audio, photo, icons live in `public/` so they ship in build output.
- Bounce animation implemented as a DOM element with JS-driven position/velocity, velocity + color randomized on edge collisions; glitch effect retained.
- Build verified; references updated to `public/` paths.

## Open questions & assumptions

- User iterates actively on the scare-screen behavior; expect further tweak requests (speed, colors, text).
- Assumed the zip is the full desired feature set beyond user-directed changes.