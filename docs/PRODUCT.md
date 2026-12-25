# Product: Chinese Learning

Free, offline-first PWA for learning Chinese. See [README](../README.md).

## Who it is for and the job it does

- Vietnamese-speaking learners studying HSK 1-6 vocabulary, grammar and common sentences. (manifest.json, README)

## Main flows

- Lessons by HSK level, flashcards, listening and writing drills, mini-games. (README, manifest.json)
- Vocabulary and listening screens play each item at normal and slow speed. (docs/superpowers/specs/2026-06-12-pronunciation-coach-design.md)
- Speaking practice compares speech recognition output with the target text, in offline, online or hybrid mode. Hybrid is the default. (docs/superpowers/specs/2026-06-12-speech-placement-design.md)
- Placement test: 20 questions across HSK 1-6, ending in a suggested level and per-level breakdown. (same spec)

## Invariants

- Offline mode always works without an API key. (speech-placement spec)
- A failed or unconfigured online call falls back to offline scoring without breaking the session. (speech-placement spec)
- Existing saved progress stays compatible when state is extended. (speech-placement spec)
- Unsupported speech recognition shows a clear message and leaves the rest of the screen usable. (speech-placement spec)
- Installable and usable offline through the service worker. (README, sw.js)

## Deliberately not done

- No backend and no paid audio provider. (pronunciation-coach spec)
- No chatbot conversation (out of scope for the speech change). (speech-placement spec)
- No framework and no build step. (README)
- No Page Agent demo widget; a static test rejects it. (scripts/test_pronunciation_static.mjs)

## Not decided yet

- Whether downloadable offline audio, speech-to-score beyond the current practice, or a layout redesign will ever be in scope. The pronunciation spec only excluded them from its first version.
