# Contributing to ARA 2626 — Meteorologist · Rain

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that sharpen how the Meteorologist diagnoses rain — fronts, convection, orographic lift, rain-rate versus accumulation — are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` in a browser. No account, no required server, no build step, no tracking. Observations stay on the device unless the user shares them.
- **i18n parity:** every user-facing string exists in English, Português, and Español with the same meteorological meaning. A new key in one language means new keys in all three.
- **Forecast honesty:** separate observation, forecast, and speculation; prefer ranges over false precision; never contradict official severe-weather warnings.
- **Small, specific changes:** one concern per commit or pull request, naming the rain mechanism affected.

## Before you commit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks page structure, trilingual strings, and required files (READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, workflows). CI runs the same command on push and pull request.
2. Open `index.html` and switch through EN/PT/ES, confirming nothing is blank or untranslated.
3. Keep numbers (mm, mm/h, wind, freezing level) consistent across the guide and scenarios in all languages.

## What to contribute
- Case studies of real rain events with the synoptic diagnosis that explains them.
- Terminology fixes in PT/ES that preserve meteorological precision.
- Accessibility improvements that keep the page dependency-free.
- Tests for new strings or files in `tests/run.mjs`.

## What not to add
Remote APIs, analytics, or accounts; single-language features; wording that presents the agent as an official warning source.

## Reporting problems
Give place, time window, observations you entered, language selected, and the answer versus what the synoptic situation justified.
