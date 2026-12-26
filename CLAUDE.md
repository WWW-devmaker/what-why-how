# What · Why · How

Browser learning game. A statement about a topic is classified as WHAT (a definition), WHY (the purpose, plus one condition where it fails) or HOW (a mechanism with its conventions stated). Fill-the-blank cards add retrieval practice.

## Files
- `index.html`: baseline, the Jun 11 2026 build. One file, no framework, no bundler. Only external dependency is Google Fonts (Instrument Serif, DM Sans).
- `builds/xai-finance.html`: variant for xAI finance-assessment prep. 7-day plan, Critique mode, error log kept in localStorage under `wwh-xai`. Its gold items and critique items are hand-built calibration data: never let the model regenerate them.

## How the baseline works
- A round is 8 cards. Each card runs fill-the-blank, then a confidence tap (Confident / Not sure), then classify.
- A miss on classify is requeued 2-3 cards later as a "Review" card. A streak of 2+ that breaks shows a short note.
- Results screen: score ring plus a What/Why/How mastery triangle (classify accuracy only).
- Questions come from `fetchQ()`, which calls the Anthropic Messages API from the browser with the key typed into `#api-key-input`. On any failure it falls back silently to built-in sets: full sets for the 12 topics on the home screen, generic filler only for topics the player types in. Nothing is saved; the key is not persisted.

## Rules
- Phone first. It must work at 390 px wide. Check at that width before calling a change done.
- Keep each build a single static HTML file unless asked to split it.
- Never put an API key in a file or a commit.
- One change per commit. Show the diff before committing.
- Keep the look: dark editorial. bg #0e0e10, text #f0ede8, What #e8c170, Why #9b8cff, How #5dcea8.
- No build step. Preview by opening `index.html` in a browser, or serve the folder with any static server.

## Known issues (do these first)
1. **Retired model.** Both builds call `claude-sonnet-4-20250514`, which Anthropic retired on 2026-06-15; requests to it now error. Every AI-generated round since then has fallen back to the built-in questions without telling the player. Switch to `claude-sonnet-5-5`, test with a real key on a custom topic, and show a visible message whenever the API call fails.
2. **No phone layout in `builds/xai-finance.html`.** Fixed 220 px sidebar and no media query. Needs a day picker that collapses the sidebar on narrow screens.
3. **Key in the browser.** Before any public launch, move the API call behind a small serverless proxy so no key lives on the page, and rate-limit it there.
