# Psych 3890 (GLM) — course website

"Advanced Psychological Statistics: The General Linear Model and Beyond", Spring 2027, Mon/Wed 10:00–11:20. Co-taught with another instructor who does not edit this repo. Started from the 2026 files (first commit = unchanged 2026 copy).

Quarto website: lectures are revealjs decks with live R code, homework are Quarto docs. Audience: students who have had one statistics course and are new to regression in R.

## Layout
- `_quarto.yml` (navbar: Home, Lectures, Homework, Syllabus; lux theme). `index.qmd`, `lectures.qmd`, `homework.qmd`, `syllabus.qmd` (a normal page; its schedule must match `lectures.qmd`, `homework.qmd` and the quiz dates).
- Lectures: file numbers do NOT match teaching order; `lectures.qmd` has the order. Every taught deck is linked.
- **GLM basics** (`1-intro`, `2-Basics`, `3-Basics`, `4-Basics`, `multiple`) are the most important unit and heavily scaffolded: five decks, each titled with its question and nothing else (no subtitle, no "GLM basics" label, not repeated on the "Today" slide), a "Where we are" map, numbered parts, "Check yourself" slides with answers, a word list, and the same sleep-and-mood world (`mood = 20 + 5 * sleep + e`). `basics-guide.qmd` is the one-page reference. Keep all of these in step.
- **Pace (from past years):** GLM basics takes 6 to 7 classes, interactions 3 to 5. Never plan a deck as one class because of its slide count: In 2027 basics gets 7 classes: `2-Basics` 2, `3-Basics` 1, `4-Basics` 2, `multiple` 2; `6-interact` gets 2, Bayes 3, machine learning 3. Every class has a topic (no catch-up, guest, check-in or wrap-up days).
- **Never cut last year's material** when rewriting a deck (PI, Dec 28). Compare with the 2026 originals in Box before finishing.
- `diagnostics.qmd` and `causal.qmd` are **not taught in 2027** (PI's decision, Dec 28): kept in the repo, not rendered or linked. Don't refer to them in other decks.
- Homework: `homework.qmd` has the order. `5-hw.qmd` exists but isn't linked.
- `pvalues.qmd` and `8-sem.qmd` were rebuilt in Dec 2026 from Keynote PDFs; figures in `img/`.
- Data: CSVs in the top folder, served on the site; decks and homework use local copies, never links to old repos.
- `*.rds` fits are gitignored (kept on this Mac, originals in Box). Never delete them; don't refit long models without asking.
- Live site: <https://josh-jackson.github.io/glm27/>.
- `_site/` is rendered locally and committed; `.github/workflows/publish.yml` uploads it to GitHub Pages on push to main (no build on GitHub).

## Conventions
- **Decks teach by simulation.** Pattern: build a world where we choose the truth → fit the model and compare with the truth → repeat it 1,000 times → break it. Simulation code is short and visible; plot code is folded (`#| code-fold: true` on that chunk); each deck opens with the question it answers and ends with a summary and "Your turn". Set a seed, and re-check the text against the output after changing a simulation.
- tidyverse, broom, lavaan, lme4, brms; avoid deprecated functions.
- Deck front matter: `scrollable: true`; long slides get `{.smaller}`. Don't turn on global `code-fold` (exception: `2-Basics`, `3-Basics`, `4-Basics`, `multiple`, `5-interact` and `6-interact` fold all their code, at the PI's request, so text and output must make sense without it; `2-Basics` also hides the busiest results behind "Show the results").
- Tone: conversational, a bit irreverent. Keep it.

## Workflow
- Read `PROJECT_STATUS.md` first; update it after each completed task and commit it with the work.
- Planning notes are in the Obsidian vault: `Teaching/General Linear Model/`.
- Render one file: `quarto render <file>.qmd`; whole site: `quarto render` (about 3 minutes). `_environment.local` (gitignored) points Quarto at CRAN R.
- **Never push without asking**: pushing publishes to students. Commit in small, described steps.
- **Public repo:** never commit grades, student names or work, quiz questions, answer keys, or private submission links. Quizzes and keys live in Box, not here.
