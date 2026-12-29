# Project status: Psych 3890 (GLM), Spring 2027

Read this first; update it after each completed task. Planning notes are in the vault (`Teaching/General Linear Model/`). This repo will be public: keep this file free of anything private.

**Last updated:** 2026-12-29 · **First class:** Wed 2027-01-20

## Where things stand
- Every lecture deck rewritten around simulations (Dec 28): build a world, fit it, repeat it, break it. Real-data examples kept.
- Reorganized (Dec 28): every deck opens with one question and ends with a summary. GLM basics is five decks, one question each (`1-intro`, `2-Basics`, `3-Basics`, `4-Basics`, `multiple`) plus a guide page (`basics-guide.qmd`). Order after basics: interactions (now with polynomials and three-way), review, p-values, `power.qmd` (false positives, power, replication), resampling, logistic, SEM, multilevel, Bayes, machine learning. The Bayes deck no longer repeats itself. Multilevel output has "how to read" slides.
- `pvalues.qmd` and `8-sem.qmd` were rebuilt from the old PDFs.
- Homework: checked against the new decks (Dec 28); four fixes. The assigned models run on the data files.
- Homework 6 to 9 renumbered to match: 6 logistic, 7 SEM, 8 MLM, 9 Bayes and ML (file names unchanged).
- Live at <https://josh-jackson.github.io/glm27/>; every push to main republishes. The 2027 syllabus is a web page now, marked as a draft.

## Next steps
1. Instructor: look through the rewritten decks (in progress, slide by slide with Claude). Decks 1 to 5 are done and published; `5-interact` and `6-interact` are revised but not published; `review` is next.
2. Instructors: settle the grading plan, then fill in the TBAs in `syllabus.qmd` (room, office hours, contact details) and remove the draft note.
3. Homework: rename files to match their numbers, add 2027 due dates.

## Session log
- 2026-12-29: started the slide-by-slide review. `1-intro`: subtitle added so it matches the other basics decks (GLM basics 1), repeated question removed from "Today", simulation slide retitled, "Where we're going" slide removed. Basics renumbered as five questions in all five decks and the guide; deck 2 now asks "How do I interpret the model?"; repeated question removed from the "Today" slides. Then the question became each basics deck's only title (no subtitles); lectures page, guide, HW 2 and syllabus schedule match. `2-Basics` revised from the PI's slide notes: residuals slide and "Why 0 and 1?" (20 and 25) slide added, coding schemes reworked, code folded, answers moved to speaker notes, two slides removed. Code also folded in `3-Basics`, `4-Basics` and `multiple`, with labels added where output relied on it. `3-Basics` revised from the PI's slide notes: warm-up and three slides removed (what is regression, ten people, exam simulation), residuals shown before scoring a line, plain hours of sleep instead of `extra`. `4-Basics`: warm-up, lines under part titles and the MSE slide removed (MSE is now a line on the sigma slide), closing explanations moved to speaker notes; "Why N - 2" and "R-squared can be tricky" slides removed, sample-size plot redrawn. `multiple` revised from the PI's slide notes: warm-up and three slides removed (partial and semi-partial correlations, See R, correlated-predictors simulation), titles taken off the two `summary()` printout slides. Lectures page back to a plain numbered list like 2026 (no units, no question after each title). Decks 1 to 5 and the new lectures page published. `5-interact`: code folded, with equations and labels added where the output relied on it; revised from the PI's notes (guess-the-shape exercise and its plot removed, closing explanations moved to speaker notes, first two slides retitled "Additive effects" and "Joint effects"). `6-interact`: code folded, subtitle and slide 2 question removed, true values and labels shown where the output relied on the code; closing explanations moved to speaker notes, two "Build it" slides retitled.
- 2026-12-28: 7 classes of basics, no check-in/guest/catch-up/wrap-up days, 3 days each for Bayes and ML. Compared every deck with its 2026 original and put back what the rewrites had dropped (mostly in the four basics decks). Published Dec 28.
- 2026-12-28: schedule rebuilt on past pace (6 classes of basics, 4 of interactions with review); diagnostics and causal models taken out of the course. Published Dec 28.
- 2026-12-28: lectures reorganized; GLM basics rebuilt with scaffolding; syllabus, homework page and quiz order updated. Published with the PI's OK.
- 2026-12-28: syllabus rewritten as a web page for 2027; draft published with the PI's OK.
- 2026-12-28: factorial and resampling homeworks added to the homework page.
- 2026-12-28: homework checked against the new decks; public repo and Pages site created.
- 2026-12-28: all decks rewritten around simulations, lecture order changed, site rendered.
- 2026-12-28: repo started from the 2026 files; light proof; two decks rebuilt; site rendered.
