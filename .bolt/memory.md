# Project memory

## Product intent & audience

- Prank/entertainment app: Turkish-language static web app with a menu screen ("DESEN AKADEMİ HACK İNDİR" green button) that triggers a full-screen horror/scare screen.
- Delivered as a user-provided zip of prebuilt files; no prior codebase existed.

## Brand personality & voice

- Turkish UI copy; playful "prank" tone on the surface, horror-themed payoff.

## Visual design & UX direction

- Two states: menu screen (green button) → full-screen scare screen with glitch (color-shift) effect.
- Scare screen: a single large "HACKLENDİN" text element (does NOT multiply) that bounces DVD-logo style, changing speed and color on each bounce (red, green, yellow, cyan, pink, white cycling).
- User explicitly rejected multiplying/duplicating elements — keep to one bouncing element.
- Sound plays on entering scare screen; autoplay handled with an on-screen "DOKUN" (tap) fallback hint.
- A dimmed "KAPAT ✕" button sits top-right of the scare screen; tapping stops sound, exits fullscreen, returns to menu — user wants an always-available way to end the prank.
- Must work on both mobile and desktop.

## Decisions, constraints & rationale

- Source of truth is the user's zip: `index.html`, 8 audio files, one photo, icons, manifest, service worker.
- Vite added for preview/build; no `publicDir: false` (caused missing assets). Audio, photo, icons live in `public/`.
- Bounce animation: DOM element with JS-driven position/velocity, randomized on edge collisions; glitch effect retained.
- Audio must persist across tab/background switches (resume on visibility/page return); user accepted that full browser close still stops audio (browser limitation).
- Build verified.

## Open questions & assumptions

- User iterates actively on scare-screen behavior; expect tweaks (speed, colors, text, exit behavior).
- Assumed the zip is the full desired feature set beyond user-directed changes.