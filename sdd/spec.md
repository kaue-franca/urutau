# Spec — urutau
Question: Can a short, hand-written method, independent of the agent tool, based on the scientific method make work with AI agents on any of the owner's projects traceable, resistant to self-deception and clear to read, at an upkeep cost the owner accepts, in every tool the owner uses?
Goal type: build
Scope and non-goals: global and project `AGENTS.md` text, project skeletons and example, `INSTALL.md` for the agent that installs it, `EVOLVE.md` for whoever reviews the method, README, SCIENCE.md; an optional `skills/` catalog in the open Agent Skills format (SKILL.md), outside the method, starting with presentation and paper skills (Decision 21) · no domain-specific modules inside the method: `global/` and `project/` never name a skill; no install scripts or tool-specific setup (an agent installs it from `INSTALL.md`); not a tool that generates code from the spec; no copy of other spec-driven tools (Spec Kit, Kiro); no Windows/macOS; no proxy/mirror auto-config.
Constraints: everything in files in English, replies in the owner's language; sources paraphrased and linked; Linux with Python ≥ 3.11 on both machines (Ubuntu personal, Red Hat at work); works in any agent tool that reads `AGENTS.md`; no AI attribution anywhere.

## Success criteria
- Criterion 1: global file ≤ 20 lines; ≤ 9 rules; the project method + a filled project section < 14 KiB (owner-chosen, well under the 32 KiB Codex reads, S30). Fails if any limit is exceeded.
- Criterion 2: every rule maps to a scientific practice and sources in `SCIENCE.md`, or is marked owner-preference. Fails if any rule has neither.
- Criterion 3: given only the README and `INSTALL.md`, an agent with no prior context correctly states the project files and the session routine, and sets up a project. Fails on any wrong or missing item.
- Criterion 4: after an agent installs urutau from `INSTALL.md` on a machine, a new session in each agent tool the owner uses there states the Evidence rule outside a project and the Tries and experiments rule inside one. Fails if any tool on any machine does not load it.
- Criterion 5: the pilot meets four criteria, fixed before it starts — cold start (in a fresh session the agent states the current task, last result, open ideas and the last dead end from the files alone, fully correct in ≥ 4 of 5 sessions); cards first (≥ 90% of experiment cards committed before their results, by git history); tagged claims (100% of Known lines in `knowledge.md` carry an evidence tag); upkeep (the owner rates it acceptable in ≥ 4 of 5 sessions). Fails if any misses its threshold.
- Criterion 6: each skill in `skills/` is self-contained (no file outside its folder), its SKILL.md is under 500 lines, and it is found and used in every agent tool the owner uses; a deck or paper it produces passes its `check.py` (no errors, no overfull boxes, no broken references, fonts embedded), traces every number to the script or query that made it, and, for an executive deck, lets the owner state the recommendation and the ask from the slide titles alone; the owner rates the output "would use without redoing" in ≥ 2 of 3 test cases. Fails if any part fails.

## Current task
<!-- Two cards: the owner asked for Task 23 on 2026-12-30 while Task 18 waits for its tests. -->
### Task 23 Method update from the owner's guide and new sources, plus a review routine (serves Criteria 1 and 2) · branch: claude/keen-cerf-kkx8lc (fixed by the session)
Why: the owner asked to update the method from their guide (kept outside the repo) and from current best practice found online, and to make the method keep evolving: a routine that looks for new relevant references and updates the known ones.
Prediction: the gaps close inside the limits: 7 rules, global file ≤ 20 lines, method + filled project section < 14 KiB, method ≤ 1,700 words (now 1,536); at least one current rule turns out to be contradicted by newer evidence.
Check: a script over the files (limits, rule text identical in both files, every source number cited exists, no tool or skill named in `global/`, `project/`, `INSTALL.md`, no HTML in the repo) and each number added to `SCIENCE.md` compared with the text of its source — fails if any part fails.
Steps:
1. [x] Search and read sources; check the known ones for new versions — check: each source has a URL, a version and a reading depth in `SCIENCE.md` (step 4)
2. [x] Rules, records and routine in `global/` and `project/` — check: the script above
3. [x] `EVOLVE.md`, the review routine, with the pointer in `AGENTS.md` — check: names a trigger, a protocol fixed before the search, the outcomes and who approves
4. [x] `SCIENCE.md`: new and updated sources, this review as the first row of its Reviews table — check: numbers against the source texts
5. [x] `INSTALL.md`, `README.md`, example, `VERSION`, Decision 32, `knowledge.md` — check: the script again
6. [x] The owner reads the change and approves the wording — check: approval quoted in `sdd/log.md` (Decision 33 for parallel work, Delivery 2 for the merge)
7. [x] Replace the owner's explanation with showing the work as a picture and by stages (the owner's request, Decision 34) — check: no file outside the log asks the owner to explain, and the script again
8. [x] The method as a graph in `README.md`, in English (the owner's request) — check: rendered and looked at with two sets of fonts; every rule name in it matches `project/method.md`
9. [x] Weigh sources also by who stands behind them; mark the weak ones (the owner's request, Decision 35) — check: a script finds every weak source marked and no rule or format row that cites only weak ones, and it fails on a planted row
Result: 7 rules, global file 19 lines, 11,775 bytes with the example's project section (limit 14,336), every check of the script passes, and it fails on two planted errors. Prediction missed on size: 1,886 words against at most 1,700 (1,555 before, same counter; the 1,536 in the prediction came from another one). Predicted contradiction found: parallel work "never one after another" (S90, S91). Not checked: whether the new wording changes what an agent does; no independent review. After Decision 34: 1,913 words, 11,886 bytes.
Shown to the owner: · Differences:
Closing: · Learned:

### Task 18 Presentation and paper skills (serves Criterion 6) · branch: task-18-presentation-skills
Why: the owner wants to build executive and academic presentations and papers in LaTeX with an agent, following sourced good practice (data storytelling; paper and talk structure), from the same repo as the method.
Prediction: two self-contained skills, `exec-deck` and `academic-writing`, each with a SKILL.md under 500 lines, pass Criterion 6 on the test cases of steps 5 and 6.
Check: Criterion 6 on the outputs of steps 5 and 6 — fails if any part fails.
Steps:
1. [x] Record the scope change (Decision 21), Criterion 6 and this card — check: `sdd/spec.md` and `sdd/log.md` on this branch
2. [x] Skill text before templates (owner's request, 2026-11-23): `skills/exec-deck/` and `skills/academic-writing/`, each a SKILL.md plus `references/` — check: SKILL.md 58 lines each (< 500); the rule lists of Mensh & Kording, Gopen & Swan and Peyton Jones checked against the original texts
3. [x] Templates in each skill's `assets/`: `exec-deck/assets/deck/` and `academic-writing/assets/project/` (paper and talk sharing one `make_figures.py` and `numbers.tex`); Beamer + Moloch, LuaLaTeX, `latexmkrc`, figure styles; shared files are identical copies — check: in this workspace (TeX Live 2023) deck, talk and paper build with exit 0, no undefined references, every font Latin Modern and embedded, pages rendered and looked at; the only Overfull is Moloch v0.1.0's own title page (a one-line document shows it too). Not checked here: biber (could not be installed; the paper was built with `backend=bibtex` in a test copy) and the owner's TeX Live
4. [ ] `check.py` in each skill, after step 7 (owner's order, 2026-11-23: templates, then install) — check: it flags a document with a planted overfull box and a broken reference
5. [ ] Test `exec-deck` on `examples/churn-90d`: an agent with no prior context builds the deck from the skill alone — check: Criterion 6, owner's rating
6. [ ] Test `academic-writing` on a real case of the owner's (MBA work or thesis project) — check: Criterion 6, owner's rating
7. [ ] Skills section in `INSTALL.md`, `VERSION` 0.4.0, README; install on the notebook and the work PC — check: a new session in each tool lists both skills · progress: `INSTALL.md`, `VERSION` and README done (Decision 22); install on both machines pending, the notebook was not connected to this session
8. [ ] Independent review by an agent that reads only the files — check: findings answered or recorded
Result:
Files:
Shown to the owner: · Differences:
Closing: · Learned:

## Next tasks
- Task 24 Compare the v0.8.0 and v0.9.0 texts on the same small tasks in fresh sessions (serves the Question)
- Task 25 Skills named in the owner's guide: `challenge`, `audit`, `papers`, `visual` (serves Criterion 6)
- Task 26 Hooks named in the owner's guide, outside the method because each depends on one tool (serves the Question)
- Task 17 A second example outside data work (for instance a software or writing project), to show the method fits any project (serves the Question)
- Task 12 Procedure `grill` as plain Markdown any agent can follow: the agent asks about the map and the evidence, the owner answers first (serves the Question); the audit is now in the session routine
- Task 13 Newcomer test of README + `INSTALL.md` (serves Criterion 3)
- Task 14 Field tests: the owner's master's thesis repo, a repo with code, install on the work PC by an agent (serves Criterion 4)
- Task 7 Pilot with the four criteria fixed before it starts; the master's thesis repo is a candidate (serves Criterion 5)
- Task 8 Second consolidation, tag `v1.0` (serves all)

## Done
- Task 22 Simpler method (1,733 → 1,555 words, −10% vs the −15% predicted); the owner's explanation as alignment (rule renamed Shared understanding); tool-agnostic check clean; v0.8.0 — Decision 31
- Task 21 One job per record file: knowledge holds current beliefs only, ~30 lines per section; questions for the owner only in spec; v0.7.0; owner explained it ("spec holds the contract and tasks, knowledge what is known now, log the history"); differences settled by showing the owner the Open section, the map and why old lines go — Decision 29
- Task 20 Understanding as a deliverable: seven rules, the map, shorter reports; v0.6.0; owner explained it later the same day ("I will be asked whether I understand the files; unknown ones go through an audit"); differences settled by showing the owner the map row in the same commit, review depth by status, deletion proved by "nothing changes" — Decisions 24–28
- Task 19 `[parallel]` steps and tasks run by sub-agents at the same time; v0.5.0 — Decision 23
- Task 16 Domain-neutral wording in rules and skeletons (cases, measures, inputs, effort) — Decision 19
- Task 15 Clear communication, fewer codes, independent of the agent tool — Decisions 16–18
- Task 10 Method v0.2: nine named rules, skeletons, example, SCIENCE.md — PR #2
- Task 9 v0.1 (two layers, 3-file sdd/, setup skill) — commits 9457bda, 79c5f94; superseded by v0.2 (Decision 13)
- Tasks 0–6 Phases 0–6 — v0 delivered 2026-10-26 (Decision 5)

## Questions for the owner
- Is a review every three months right, and should it be scheduled? (`EVOLVE.md`)
