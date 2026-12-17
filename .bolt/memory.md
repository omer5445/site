# Project memory

## Product intent & audience

- Prank/entertainment app: Turkish-language static web app with a menu screen ("DESEN AKADEMİ HACK İNDİR" green button) that triggers a full-screen horror/glitch screen.
- Delivered as a user-provided zip of prebuilt files; no prior codebase existed.

## Brand personality & voice

- Turkish UI copy; playful "prank" tone on the surface, horror-themed payoff (glitch effects, full-screen scare).

## Visual design & UX direction

- Two states: menu screen (green button) → full-screen horror screen with glitch effect.
- Sound plays on entering horror screen; browser autoplay restrictions handled with an on-screen "DOKUN" (tap) fallback hint.
- Includes PWA scaffolding: manifest, icons (2 sizes incl. 512), service worker for offline use.

## Decisions, constraints & rationale

- Source of truth is the user's zip: `index.html`, 8 audio files, one photo, icons, manifest, service worker.
- Added package definition + Vite config to make the zip's static app previewable/buildable; no `publicDir: false` (caused assets to be missing from build).
- Audio files, photo, and icons moved to `public/` so they ship in the build output; references updated accordingly.
- Build verified: page, audio, photo, icons, and manifest all included in output; missing-package-file error resolved.

## Open questions & assumptions

- No `.bolt/prompt` global instructions exist yet.
- Assumed the zip is the full desired feature set; no changes to its design or logic beyond build integration.