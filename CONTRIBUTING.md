# Contributing — ARA 3079 Fantasy Guide

Thank you for helping guide travellers through the Enchanted Forests.

## Ground rules
- **Local-first:** no accounts, no tracking, no network calls required for core use. Itineraries and trip logs stay in the user's browser; export/import is file-based.
- **i18n parity:** every user-facing string and document section exists in English, Portuguese (pt-BR) and Spanish. When you add or change text in one language, update the other two in the same change; missing translations must be flagged, never silently dropped. Local place names stay intact in all three.
- **Safety first:** every route needs rest stops, a turnaround rule and a marked way back. Never publish a trail without its return.
- Keep changes small, specific and testable.

## Development
- Open `index.html` in a browser — no build step.
- Run the test suite before submitting:

```sh
node tests/run.mjs
```

- CI runs the same command on every push and pull request.

## Pull requests
1. Describe what changed and why, in any of EN/PT/ES.
2. Confirm `node tests/run.mjs` passes.
3. Confirm i18n parity for any text you touched.
4. Note any new trails, rest stops or hazards you added, with season and moon guidance.
