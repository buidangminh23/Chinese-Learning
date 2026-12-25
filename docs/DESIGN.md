# Design

## Structure

- Plain HTML, CSS and JS; the UI and logic live in `index.html`, word data in `words_hsk*.js`. (README)
- UI language is Vietnamese. (index.html, manifest.json)
- Dark theme by default with a light toggle; the choice is saved with progress. (index.html)

## Audio

- All audio buttons go through the shared pronunciation layer (`speakChinese`, `stopChineseAudio`); a new playback stops the previous one. (pronunciation-coach spec)
- The system voice is preferred (`PRONUNCIATION_SOURCE = 'systemFirst'`). (scripts/test_pronunciation_static.mjs)
- Audio failures must not freeze the UI; empty text returns without error. (pronunciation-coach spec)

## Service worker

- Navigation is network-first with a cached fallback; TTS requests are network-first; other assets are cache-first. (sw.js)
- Changing cached assets means bumping the cache name in `sw.js` and the matching `SW_VERSION` in `index.html`, then updating the static test. (scripts/test_service_worker_static.mjs)

## Banned patterns and budgets

- No one-sided colored accent stripes (`border-left`/`border-right` over 1px, `inset Npx 0`). One existing rule in `index.html` (grammar note) violates this; fix it when touched.
- New or changed screens: screenshots of each state shown in chat and approved before release.
- LCP at most 2.5 s, INP at most 200 ms, CLS at most 0.1.
- Keyboard usable, adequate contrast.

## Testing

- Static checks: `node scripts/test_pronunciation_static.mjs`, `test_speech_placement_static.mjs`, `test_service_worker_static.mjs`. (scripts/)
- Then check in a browser: app loads, audio buttons respond, no console errors. (pronunciation-coach spec)

## Not decided yet

- Responsive rules beyond the existing breakpoints, and a written color and type system.
