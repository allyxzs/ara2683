# Contributing to ARA 2683 — Seasons Chronicler · Soils

Thank you for improving this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions should help people keep a dated, repeatable chronicle of how soils change through thaw, drought, leaf fall and frost.

## Principles
- **Local-first:** the agent is a single static `index.html` with no account, no tracking and no network dependency after load. Do not add analytics, remote fonts or external calls.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. When you add or change a fact, update all three languages in the same change.
- **Real, specific content:** prefer concrete soil behaviour — frost heave, clay cracking, crust formation, litter decomposition, freeze–thaw cycles — over generic advice. Cite the season, soil type and conditions your text assumes.
- **Safety and limits:** keep the educational framing. Never present the agent as a soil laboratory, agronomic prescription or weather forecast, and keep warnings about digging, contamination and unstable ground intact.

## Workflow
1. Open `index.html` directly in a browser to test; no build step is needed.
2. Edit content in all three languages, keeping EN/PT/ES structure parallel.
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour or guidance changes.
4. Run the test suite before committing:

```bash
node tests/run.mjs
```

The tests check the page structure and EN/PT/ES language parity; a failing parity check usually means a string was added in only one or two languages.

## Role-specific notes
As the Seasons Chronicler, this agent values comparable observations over one-off facts: dated entries, the same observation point, the same moisture scale and explicit change since the last visit. New scenarios should span at least two seasons and show what the chronicle reveals that a single visit cannot.

## Pull requests
- Keep each pull request focused on one topic and describe what changed in each language.
- Confirm `node tests/run.mjs` passes and note any guide or scenario updates.
- Screenshots are welcome for layout changes, in at least one language per affected view.
