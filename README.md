# What · Why · How

A learning game. Read a statement about a topic, fill the blank, then decide whether it is a **What** (definition), a **Why** (purpose, and when it breaks) or a **How** (mechanism, with conventions stated). Single-file HTML, no build step.

## What's here

| Path | What it is |
|---|---|
| `index.html` | **The main game**, grown from the Jun 11 build. Topic introduction, 12 built-in topics, animated pictures in two art styles, fill the blank, classify, spaced repeats of misses, mastery triangle. |
| `builds/topic-animations-dec-26.html` | The main game as it was live on Dec 26, kept as an earlier build. Still has the API key box. |
| `builds/xai-finance.html` | xAI finance-prep build (Aug 19): 7-day plan, Critique mode, error log. **No phone layout yet.** |
| `CLAUDE.md` | Project notes that Claude Code reads at the start of every session. Includes the known issues. |
| `.gitignore`, `.nojekyll` | Keeps keys out of git; tells GitHub Pages to serve the files as they are. |

## Set up (once)

1. **Unzip**, open the Claude desktop app, go to the **Code** tab and choose the `what-why-how` folder. The Code tab needs a paid Claude plan.
2. **Paste this prompt.** It builds the history so your first commit is the Jun 11 file:

   > Initialize a git repo here on a branch named main. Make the first commit with only `index.html`, using the author date 2026-06-11T21:35:00-04:00 and the message "Jun 11 build". Make the second commit with everything else ("Add xAI build and project notes"). Make the third commit replace the retired model ID `claude-sonnet-4-20250514` with `claude-sonnet-5-5` in both HTML files ("Move to a current model"). Then show me `git log`.

3. **Put it on GitHub.** Create an empty repo at github.com/new (no README, no licence), then run the two commands GitHub shows you, or ask Claude Code to do it:

   ```
   git remote add origin https://github.com/YOUR-NAME/what-why-how.git
   git push -u origin main
   ```

4. **Put it online** so your phone opens a link instead of a downloaded file: repo > Settings > Pages > Source: *Deploy from a branch* > `main` / `(root)` > Save. GitHub shows the address on that page; the first publish can take several minutes.
   - A free GitHub account can only publish **public** repos.
   - GitHub's Pages docs say it isn't meant for running a business or e-commerce site. Fine for testing; choose another static host before you charge anyone.

On your phone, use the browser's *Add to Home Screen* so it opens like an app.

## Going back to a version

```
git log --oneline                        # find the commit
git restore --source=<hash> index.html   # bring that version of the file back
```

Or tell Claude Code: "Restore index.html to the Jun 11 build."

## First tasks

See **Known issues** in `CLAUDE.md`.
