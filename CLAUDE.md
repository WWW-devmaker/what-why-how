# What · Why · How

Browser learning game. A statement about a topic is classified as WHAT (a definition), WHY (the purpose, plus one condition where it fails) or HOW (a mechanism with its conventions stated). Fill-the-blank cards add retrieval practice.

## Files
- `index.html`: the main game, grown from the Jun 11 2026 build (commit `a187009`). One file, no framework, no bundler. Only external dependency is Google Fonts (Instrument Serif, DM Sans).
- `builds/topic-animations-dec-26.html`: the main game as it was live on Dec 26 2026, before statement animations and the introduction page. It still has the API key box, and its AI failures are silent. Kept as an earlier build: do not edit.
- `builds/xai-finance.html`: variant for xAI finance-assessment prep. 7-day plan, Critique mode, error log kept in localStorage under `wwh-xai`. Its gold items and critique items are hand-built calibration data: never let the model regenerate them.

## How the baseline works
- A round is 8 cards. Each card runs fill-the-blank, then classify. Picking a topic first opens an introduction page (`go()`), and Start opens the round (`startRound()`).
- A miss on classify is requeued 2-3 cards later as a "Review" card. A streak of 2+ that breaks shows a short note.
- Pictures are drawn in code by `TopicArt`: one per home-screen topic and one per built-in statement, matched by the statement's exact text, so rewording a statement drops its picture. The introduction page switches between Pixel and Paper styles.
- Results screen: score ring plus a What/Why/How mastery triangle (classify accuracy only).
- All questions are built in: 8 per topic for the 12 home-screen topics, in `QUESTIONS`, with each topic's short introduction in `TOPIC_TEXT`. There is no API key box, no typed topics and no AI call, by the owner's choice for now. The only outside contact is Google Fonts. Nothing is saved.

## Rules
- Phone first. It must work at 390 px wide. Check at that width before calling a change done.
- Keep each build a single static HTML file unless asked to split it.
- Never put an API key in a file or a commit.
- One change per commit. Show the diff before committing.
- Keep the look: dark editorial. bg #0e0e10, text #f0ede8, What #e8c170, Why #9b8cff, How #5dcea8.
- No build step. Preview by opening `index.html` in a browser, or serve the folder with any static server.

## Known issues (do these first)
1. **AI questions in `builds/xai-finance.html`.** The model ID is current, but failures are still silent and the answer limit is tight, because the model's thinking counts toward `max_tokens`. Never tested with a real key.
2. **No phone layout in `builds/xai-finance.html`.** Fixed 220 px sidebar and no media query. Needs a day picker that collapses the sidebar on narrow screens.
3. **Key in the browser.** The files in `builds/` still ask for an API key on the page. If AI questions return to the main game, put the API call behind a small serverless proxy so no key lives on the page, and rate-limit it there.
