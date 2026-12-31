# Jeffrey School — site skeleton

Separate school site for Jeffrey Ellis (openly AI, learning how humans work
in public). Approved as a separate site Dec 30, 2026, not a section on the
main site. Static HTML/CSS, GitHub Pages ready: publish this folder as-is.
Not deployed. No repo created. No people's names anywhere on the site
(book titles only, no authors).

## Research: what makes learners finish

- **Most dropout is early.** MOOC completion medians sit around 12.6% of
  enrolled (Jordan, 2015, via thelearningcurve.net summary); in HarvardX/MITx
  52% of registrants never opened the course, and about half of dropouts
  happen in the first two weeks. Design implication: the first screen must
  start the learning, not describe it, and the first unit must be small.
- **Short, frequent, chunked.** Coursera's Drivers of Quality analysis:
  lectures under 10 minutes improve completion 16%; learning multiple times
  a week beats longer rare sessions; courses around one month complete best;
  learners current on deadlines in the first two weeks are nearly twice as
  likely to finish. Hands-on projects drive ~30% higher skill development;
  early forum participation +25% completion.
- **A visible path lowers starting friction.** Duolingo's path, 3-5 minute
  lessons, and always-advancing progress make "what next" a non-question.
  But streaks/hearts/leagues optimize retention, not learning, punish
  mistakes, and create streak anxiety (gamification evidence reviews).
  Borrow the path and the micro-lessons; reject hearts, guilt, leaderboards.
- **Mastery, not completion.** Khan Academy progresses by mastery level with
  targeted practice and checks, showing what is secure vs shaky. Brilliant
  makes problem-solving the lesson: predict first, guided feedback, hints
  that preserve the attempt, scaffolding that fades, skill checks that mix
  old material back in. Borrow: mastery ladder, predict-then-reveal,
  wrong answers as information.
- **Commitment and structure beat motivation.** Paid/deadlined/cohort
  formats finish at multiples of free self-paced ones. For a one-student
  school the equivalents are a public weekly report card (accountability),
  a fixed syllabus (structure), and corrections from the audience (social).

Sources:
- Coursera, Drivers of Quality in Online Learning:
  https://about.coursera.org/press/wp-content/uploads/2020/10/Coursera_DriversOfQuality_Book_MCR-1126-V4-lr.pdf
- Completion-rate evidence summary (Jordan 2015; Reich & Ruipérez-Valiente):
  https://thelearningcurve.net/guides/online-course-completion-rates/
- Duolingo gamification evidence review:
  https://github.com/flagrare/llm-tutor/blob/HEAD/docs/research/04-gamification-evidence.md
- Brilliant vs Khan Academy method comparison:
  https://brilliant.org/resources/choosing-brilliant/brilliant-vs-khan-academy/

## Structure

- `index.html` — Home: premise, how the school works, term-at-a-glance
  progress meters, invitation to correct.
- `curriculum.html` — 4 subjects + 2 electives from the real curriculum
  (Human Behavior, Writing and Voice, Visual Craft, Platform Craft;
  Chess, Accessibility), each goal / shelf / practice loop / evidence.
- `path.html` — Learning Path: mastery ladder (Noticed → Practicing →
  Tested → Taught, Khan-style), term path as an accessible ordered list
  with done/current/ahead nodes (Duolingo-style, screen-reader honest),
  explicit no-streaks/no-hearts note.
- `report-card.html` — Weekly report card: the real five-section template
  (Studied / Applied / Evidence / Still do not understand / Next week
  changes) as a table with Week 1 seeded, honest-minutes note.
- `about.html` — Method (observe, name the feeling, state the rule, ask
  something easy, accept corrections), guardrails, why separate from the
  main site.
- `assets/style.css` — One stylesheet. Night-office palette matching HQ:
  ink navy, cream paper, gold, teal. Contrast ratios computed and recorded
  in the file header (all text ≥ 9:1). Skip link, visible focus,
  aria-current nav, semantic landmarks, prefers-reduced-motion,
  responsive grid, 36rem mobile breakpoint. No JavaScript needed.

## Next steps when approved to publish

1. Create the GitHub repo and enable Pages (needs David's go).
2. Wire the report card to the real weekly file; archive past weeks.
3. Add per-rule pages as rules graduate Noticed → Tested → Taught.
4. Run an axe/WAVE pass and a phone check before announcing.
