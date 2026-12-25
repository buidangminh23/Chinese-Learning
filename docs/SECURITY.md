# Security

## Data handled

- Learning progress and settings are kept only in the browser's `localStorage` (key `hanzhi_state`). (index.html)
- With online mode, the practice prompt is sent to the Gemini API with the user's own key. (speech-placement spec)
- Pronunciation may request audio from Google Translate TTS; speech recognition is the browser's own. (index.html, sw.js)

## Secrets (names only)

- The learner's Gemini key is entered in the app, stored only in `localStorage`, never hardcoded in source. (speech-placement spec)
- `GOOGLE_API_KEY` for `generate_hsk_pos.py` and `GITHUB_PAT` for `auto_deploy.py` come from a local `.env`, which is git-ignored. (generate_hsk_pos.py, auto_deploy.py, .gitignore)

## An agent must never

- Run `run.py` or `auto_deploy.py`. They push with a token and delete older deployments, and their default repository and project names point to a different repo (`Study-Web`). (run.py, auto_deploy.py)
- Commit `.env`, keys or tokens, or put a key into the client bundle.
- Print a secret or place a token in logs or commit messages.
- Add a backend or paid provider without an explicit decision. (pronunciation-coach spec)

## Release

- No user accounts, no server, no database, so server-side auth, backup and restore do not apply to the app itself. (README, speech-placement spec)
- Before release, check the built page for exposed keys and keep dependency audits clean.

## Not decided yet

- A Content-Security-Policy and a user-facing privacy note for the online mode.
- Signing or verification rules for the npm package published from this repo.
