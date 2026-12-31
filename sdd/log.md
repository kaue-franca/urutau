# Log (append-only; correct by ~~strikethrough~~, never delete)
<!-- Entries before Decision 16 in log.md use the old vocabulary: AC/SC = success criterion, EXP/TEST = experiment, EXPL/TRY = try, R1–R15/G1–G6/U1–U9 = rules now named, M1–M13 = scientific practices (now named in SCIENCE.md), E1–E4 = the four pilot criteria in Criterion 5, DEC-nnn = Decision n, T-nn = Task n, "s2" = step 2, Phase n = v0 build phase (PLAN.md, in tag v0.1.0). -->

## DEC-001 · 2026-10-26 · Adopt PLAN.md v0.2 and its §7 defaults provisionally
Context: Phase 0 needs concrete names before the owner reviews §7.
Options: wait for the owner on each item · adopt the bracketed defaults now.
Decision: adopt the defaults — SDD files in `sdd/`; `knowledge.md`; cemetery inside `status.md`; IDs EXP-001, EXPL-001, DEC-001, K-001, AC-01, T-01; Claude Code hooks deferred to after v1.0; repository private. Work happens on branch `feat/v0` (owner's request).
Consequences: (+) work can start; (−) renames are cheap now but get costlier after Phase 4. Supersedes: —

## DEC-002 · 2026-10-26 · Blinding for Phase 1 is broken for the main session
Context: `PLAN.md` and `REFERENCES.md` were both attached to the opening request, so the executing agent read `REFERENCES.md` before Phase 1. `PLAN.md` §6 Phase 1 requires a reading blind to it; §2–§3 already leak its conclusions (partial blinding acknowledged in step 4).
Options: (a) proceed and declare the anchoring in `references/comparison.md`; (b) run Phase 1 steps 1–2 in a fresh agent given only Appendix B (no `PLAN.md`, no `REFERENCES.md`), then compare in the main session; (c) owner does the blind reading.
Decision: pending owner choice at the Phase 0 CHECKPOINT; recommended (b), with (a)'s disclosure in either case.
Consequences: (b) restores blinding to the v0.2 conclusions at the cost of one extra agent run; (a) weakens `comparison.md` as an independent check. Supersedes: —

## DEC-003 · 2026-10-26 · Phase 1 blinding: fresh agents read the sources (resolves DEC-002)
Context: owner approved Phase 0 and chose option (b) of DEC-002.
Decision: Phase 1 steps 1–2 run in fresh sub-agents that receive only the Appendix B list, a neutral one-line purpose, and the analysis fields; they are told not to read `PLAN.md`, `REFERENCES.md`, `references/` or `sdd/`. Sources are split into five groups run in parallel. The main session merges their output into `references/analysis.md` and then writes `references/comparison.md` (step 3).
Consequences: (+) the reading is blind to the v0.2 conclusions; (−) sub-agents may still load the repo's root `AGENTS.md` (which names the goal but no conclusions); five readers may differ in depth — `comparison.md` declares both. Supersedes: the "pending" decision in DEC-002.

## DEC-004 · 2026-10-26 · Cite the copy actually read when a plan URL fails
Context: Phase 1 readers could not open several Appendix B URLs (TLS, 403, bot blocks) and one URL (S14) points to a press release, not the statement (`references/analysis.md`, access table).
Options: keep plan URLs only · replace them · keep both.
Decision: `references/sources.md` lists the canonical DOI/URL and, where it failed, the open copy actually read.
Consequences: (+) every claim is checkable by the owner; (−) some open copies are course pages that may disappear. Supersedes: —

## DEC-005 · 2026-10-26 · by: agent (Claude Code) · Finish v0 without the Phase 2/5/6 checkpoints
Context: owner asked to "finish a first v0, don't go beyond now" and to compile all references. Options: stop at each checkpoint · deliver v0 for one combined review. Decision: deliver Phases 2–6 as v0 for one review; no Phase 7 pilot; no new research beyond S35–S38. Results seen: n/a. Consequences: (+) usable v0 now; (−) owner validates rules, guide cards and structure afterwards (guide has a checkbox per card). Supersedes: —

## DEC-006 · 2026-10-26 · by: agent (Claude Code) · Final v0 rules R1–R14 (changes from PLAN.md §3.2)
Merged draft 1+9 (evidence) into R1 and 7+12 (report all + cemetery) into R7; added expected-before-actual (R3), mundane rivals (R4), holdout access log (R5), equal tuning budget (R6), too-good audit (R7), equivalence before "no effect" (R8), ablation (R11), "results seen" in DEC (R12); new R13 independent review. Reasons and sources: `references/sources.md` §2, `references/comparison.md` §4. Results seen: n/a.

## DEC-007 · 2026-10-26 · by: agent (Claude Code) · Add mechanism M10 Independent scrutiny (S01, S03, S04, S17, S24) for R13.

## DEC-008 · 2026-10-26 · by: agent (Claude Code) · Template changes
Goal type adds "description" (S36); EXPL carries an expected result (S04); EXP card adds artifact rivals, search budget, already seen, reviewed by (S12, S16, S17, S38); DEC adds "results seen" (S16, S20); every entry has `by:` (S19); `[established]` = replicated and reviewed, not rerun (S24).

## DEC-009 · 2026-10-26 · by: agent (Claude Code) · check.py also lints a project's sdd/ (`--project`): E2 pre-registration timing from git history, E3 tags, EXP fields (S29, S30, S33). Still three scripts.

## DEC-010 · 2026-10-26 · by: agent (Claude Code) · Modules are referenced by absolute path in the project AGENTS.md (filled by new-project.sh), because the global file cannot know where the repo was cloned.

## DEC-011 · 2026-10-26 · by: agent (Claude Code) · Add S35–S38 to the corpus; record S39–S49 as unread Phase 8 candidates.

## DEC-012 · 2026-11-22 · by: owner (request) + agent (Claude Code) · v0.1: two layers, 3-file sdd/, R15, git workflow, uv setup skill
Context: owner asked (2026-11-22) for a project-setup skill; `sdd/` with only `spec.md`, `knowledge.md`, `log.md`; the scientific method built into each task; one task detailed at a time and done step by step, later ones generic; uv setup (venv, basic libs) in every project; a branch per piece of work, merged to prod only on request; urutau as the single versioned source, installable globally AND per project — the global layer generic and broad, the project layer the method applied to the project.
Options: (a) keep one method file and add an "or" per-project copy; (b) split into a generic global layer + pinned full method per project.
Decision: (b). `global/AGENTS.md` → generic G1–G6 + git + uv (≤ 40 lines); full method → `method/AGENTS.md`, pinned into `<project>/.urutau/` by `install.sh --project` with `VERSION`; module paths relative (supersedes DEC-010). `status.md` removed (task card → `spec.md`, cemetery → `knowledge.md`); new R15 (owner-preference) and task card; uv setup folded into `new-project.sh` (still three scripts); `skills/urutau-setup` for Claude Code (outside core folders, linked by `install.sh`). `global/AGENTS.md` names the skill as one of two setup routes (a pointer, not a feature). Budget changes vs `PLAN.md` §4.1: `status.md` gone; global layer ≤ 40 lines; method keeps ≤ 100 lines / ≤ 15 rules.
Results seen: no (no pilot yet).
Consequences: (+) projects carry the method version they used and can be updated deliberately; one skill sets up a repo end to end; (−) in Claude Code both layers load in a urutau project (~80 lines, some overlap: G1–G6 restate R-rules generically); E1 cold start now depends on `spec.md` (watch in the pilot); `@.urutau/AGENTS.md` loading from a project `AGENTS.md` not yet verified in a live session (`UNVERIFIED`).
Supersedes: DEC-010; the `status.md` part of DEC-001.

## EXPL-001 · 2026-11-22 · by: agent (Claude Code) · does Claude Code load the pinned method via `CLAUDE.md` → `@AGENTS.md` → `@.urutau/AGENTS.md`? → expected: yes (nested imports) → got: yes in `~/urutau-pin-test` (quoted R15, named `.urutau/AGENTS.md`); in this repo via `@method/AGENTS.md` too; NOT loaded when the project sat in the session scratchpad under `/tmp/claude-1000/…` (no project CLAUDE.md loaded at all — environment, not the import) → next: clears the `UNVERIFIED` in DEC-012 for Claude Code; Codex still untested

## DEC-013 · 2026-11-22 · by: owner (approved) + agent (Claude Code) · v0.2: tool-agnostic AGENTS.md, one rule list, simpler vocabulary, three skills
Context: owner uses the method on a personal Ubuntu PC and a work Red Hat PC (Python ≥ 3.11), with Claude Code and, at work, mainly Devin CLI with DeepSeek. Wants everything based on AGENTS.md (CLAUDE.md only `@AGENTS.md`), a generic global AGENTS.md plus a project one, setup for 3 cases (new · own SDD · no method), an intent-audit skill and a grill-me skill, least code. Three fresh-context critics (minimalist, tools/setup, scientist/newcomer) reviewed v0.1; their synthesis was approved by the owner.
Decision: (1) project `AGENTS.md` self-contained — a versioned urutau block (method + active modules) plus a hand-written project section; no `@` imports, no `.urutau/` (Devin and Codex do not follow imports; v0.1 never reached them). (2) One rule list U1–U9: global = U1–U6, project = U1–U9; replaces R1–R15 and G1–G6; new: U3 fixed target / never weaken a test (ImpossibleBench), U4 disagree on evidence (sycophancy), U6 everything has a why. (3) Vocabulary: try / test card / decision; knowledge as Known · Assumed · Unexplained · Dead ends · Map; tags `[checked]` `[source]` `[assumed]`; success criteria `SC-nn`; pace `step|task|free`. (4) One stdlib script `urutau.py` replaces three; skills are tool-neutral SKILL.md playbooks copied to `~/.claude/skills` and `~/.agents/skills`. (5) Repo: `project/`, `examples/`, `CIENCIA.md`, `GUIA.md`, `history/`. Not handled: Windows/macOS, monorepos, proxy/mirror auto-config, Cursor/Copilot rules, cloud Devin.
Results seen: no (no pilot yet).
Consequences: (+) the method reaches every tool the owner uses; less to read and maintain; (−) v0 projects need conversion (setup case b); E1–E4 pilot criteria must be restated in the new vocabulary; Devin's global file location is UNVERIFIED (docs conflict) until tested on the work PC.
Supersedes: DEC-012 (layer split and pin), R1–R15, G1–G6.

## DEC-014 · 2026-11-22 · by: agent (Claude Code), within owner-approved DEC-013 · Restate success criteria for v0.2
Context: AC-01…AC-05 measured v0 artifacts (15 rules, `guide/index.html` cards, `install.sh`, Codex) that DEC-013 replaced. Options: keep the old ACs · restate them. Decision: SC-01 size limits for Devin (≤ 9 rules, global ≤ 20 lines, block < 14 KiB); SC-02 traceability via `CIENCIA.md`; SC-03 newcomer test of README + GUIA; SC-04 loading in Claude Code and Devin CLI on both machines; SC-05 unchanged (pilot E1–E4, restated in the new vocabulary before it starts). Results seen: no (no pilot yet; only file sizes measured in T-10 s2). Consequences: (+) criteria test what matters now; (−) owner should confirm them. Supersedes: AC-01…AC-05.

## DEC-015 · 2026-11-22 · by: owner · Rename CIENCIA.md to SCIENCE.md
Context: owner request. Decision: the sources file is `SCIENCE.md` (content stays in pt-BR); mentions of CIENCIA.md in DEC-013/014 refer to it. Results seen: n/a. Supersedes: the name in DEC-013.

## Decision 16 · 2026-11-22 · by: owner (request) + agent (Claude Code) · Clear communication, plain vocabulary, English files, no AI attribution
Context: the owner could not follow replies full of codes and coined terms (exp, expl, ac, SC-01, rule numbers); wants replies in their own language, everything in files in English, every statement sourced or marked as assumed, a short standard report, and no Co-Authored-By or AI mentions anywhere. Two sub-agents reviewed the repo (codes and their dependencies) and the research on reporting (sources S55–S69 in `SCIENCE.md`).
Options: (a) keep the codes and only add a reply rule; (b) add the reply rule and also cut the codes to what other entries must point to.
Decision: (b). A Communication section in the global file and the project method: reply language, plain words with no internal labels, and a report shape (what I understood before a task; then result, how I know, next). Rules are named, not numbered ("Disagree on evidence" → "Push back with evidence"). Numbered names only where something points to them: Task, Criterion, Try, Experiment (was test card), Decision. A try may record what was seen but never supports a claim. One name per idea: holdout, new method, pace, Dead ends, success criteria, "Worth retrying if", "Why each file exists", approval. "Unexplained" moves into Open questions. `SCIENCE.md` goes to English, reversing the "human docs in pt-BR" constraint and the language part of DEC-015. Branches are `task-<n>-<slug>`; commits `Task n step k: …`. No AI attribution anywhere. Criteria restated in words (Criterion 4 names the rules; Criterion 5 names the four pilot criteria).
Results seen: no (no pilot yet).
Consequences: (+) replies and files readable without a glossary; every rule still traced to sources; (−) entries before this one keep the old IDs (mapping at the top of `spec.md`); the out-of-date scripts still use the old names until Task 11; 11 commits on `master` keep an AI co-author line unless the owner approves a history rewrite.
Supersedes: the vocabulary part of DEC-013; the pt-BR part of the constraints and of DEC-015; DEC-014's criteria wording.

## Decision 17 · 2026-11-22 · by: owner · One agnostic method; remove domain modules and v0 build files
Context: the owner's goal is a scientific, tool-agnostic method for working with AI on any project; domain checklists (ml, rl) tie it to one kind of work, and the v0 build files (`PLAN.md`, `REFERENCES.md`, `references/`, `guide/index.html`, `CHANGELOG.md`) were no longer read.
Options: keep · move to a `history/` folder · delete and rely on git.
Decision: delete; tag `v0.1.0` (commit 842bac1) keeps them reachable; no `history/` folder. Domain needs become the owner's own skills. The guide planned for the human reader is folded into the README. Rule wording that is still data-science specific is reworded in Task 16.
Results seen: n/a.
Consequences: (+) 25 tracked files instead of 34, 69% fewer bytes (102,288 vs 333,735, measured after Task 15 step 5); nothing that works today depended on them; (−) the ml and rl checklists must be rebuilt as skills if a project needs them.
Supersedes: the modules part of DEC-012 and DEC-013; the `history/` and `GUIA.md` parts of DEC-013.

## Decision 18 · 2026-11-22 · by: owner · Independent of the agent tool; install by an agent from INSTALL.md
Context: the method is meant to work with any AI tool, which is why it is built on `AGENTS.md`; the owner never installs by hand but asks an agent to do it from this repo. The install scripts, the setup skill and `project/CLAUDE.md` were tied to specific tools and out of date. An independent review of Task 15 (22 findings) also pointed at them.
Options: rewrite the scripts as one tool-aware script · write the steps for an agent and drop the scripts.
Decision: drop `scripts/`, `skills/urutau-setup/` and `project/CLAUDE.md`; `INSTALL.md` tells any agent how to install the global rules (find its own tool's user-level file from the docs; import, link or marked copy; check), set up, update and remove urutau in a project. The method files name no tool. VERSION 0.3.0, because `global/` and `project/` changed. Criteria 3 and 4 restated without tool names; Task 11 dropped; Task 12 becomes plain-Markdown procedures.
Results seen: n/a.
Consequences: (+) one path for every tool; nothing to keep in sync per tool; (−) no mechanical check of the records (the old `check.py` already checked nothing); each install depends on the agent reading its tool's documentation correctly, so step 3 of the install checks it.
Supersedes: the scripts and skills parts of DEC-012 and DEC-013; Task 11.

## Decision 19 · 2026-11-22 · by: owner (approved) + agent · Domain-neutral wording
Context: the owner's goal is one method for any project (Decision 17); the independent review of Task 15 listed the rules and skeletons that still assumed data work (data split, seeds, resamples, leakage, the holdout, Python commands in the project section).
Decision: the rules speak of the goal, the success measure, the cases a check runs on, inputs, settings and effort; "the answer leaking into the check" and "a quirk of the chosen cases" replace leakage and data artifacts; "cases kept apart for the final check" replaces the holdout, which is named only as the data-work term. The project section has placeholder commands and an Inputs section. The rigor is unchanged: baseline reproduced, equal effort, card before the run, every run reported. VERSION stays 0.3.0, because 0.3.0 was never released before this change.
Results seen: n/a.
Consequences: (+) the same text fits software, writing or research projects; (−) the only example is still a data project (Task 17).
Supersedes: the data-specific wording of Decisions 13 and 16.

## Decision 20 · 2026-11-22 · by: owner · Remove the AI co-author line from the whole history
Context: 11 commits carried a `Co-Authored-By` line naming an AI; the owner wants no AI attribution anywhere (Decision 16).
Decision: rewrite every commit message on all branches and the tag `v0.1.0` without that line (`git filter-branch --msg-filter`); file contents unchanged (same tree before and after); force-push `master`. Commit IDs therefore changed. Entries above keep the old IDs; read them through this table — 842bac1 → eb4a983 (v0.1.0) · 3ad83b6 → 304055c · 3afaa0a → f5c1624 · 1209705 → 8f64f1d. `spec.md` and `knowledge.md` use the new IDs.
Results seen: n/a.
Consequences: (+) no AI attribution in the repo's history; (−) old IDs in this log need the table; GitHub keeps the old commits of pull requests #1 and #2 on their pages.
Supersedes: —

## Decision 21 · 2026-11-23 · by: owner (chose option A) + agent · Optional `skills/` catalog outside the method; Criterion 6
Context: the owner wants skills for executive presentations (data storytelling), academic presentations and papers, built in LaTeX, kept in this repo. The scope said "no domain-specific modules"; Decision 17 removed the ml and rl modules and Decision 18 removed `skills/urutau-setup/` because it was tied to one tool. Since then the SKILL.md format is an open standard read by several tools, Devin CLI included (`.agents/skills/`, `~/.agents/skills/`) [source: docs.devin.ai/cli/extensibility/skills, read 2026-11-23]. Plan and sources: the owner's planning doc of 2026-11-23.
Options: (A) an optional `skills/` catalog in this repo, outside the method · (B) a separate repo for skills.
Decision: (A). `skills/` holds self-contained skill folders in the Agent Skills format; `global/` and `project/` never name a skill, so the method stays domain-free. First two skills: `exec-deck` and `academic-writing` (paper and talk share one claims-to-evidence map, so they are one skill until its SKILL.md passes 500 lines). New Criterion 6 fixes how they are judged. `INSTALL.md` gets a skills section and VERSION goes to 0.4.0 in Task 18 step 7, when that file changes.
Results seen: no (nothing built yet).
Consequences: (+) one repo to version and install; skills reach every tool the owner uses; (−) the repo grows beyond the method; each skill carries its own copy of the small LaTeX base, so the copies must be kept identical.
Supersedes: the "no domain-specific modules" part of the scope; the skills part of Decision 18 (its reason, tool lock-in, no longer holds for the SKILL.md format).

## Decision 22 · 2026-11-23 · by: owner (request) + agent · Install steps for the optional skills; VERSION 0.4.0
Context: Task 18 step 7; the owner asked to install the skills right after the templates. A change to `INSTALL.md` bumps `VERSION` and gets a Decision (repo convention).
Decision: `INSTALL.md` gets "On a machine: optional skills": the agent finds its own tool's user-level skills folder in the tool's documentation, links each skill folder there (copy if links are not followed), reports missing LaTeX and Python tools without installing them unasked, and checks in a new session that the skills are listed. "Remove" also removes the links. Nothing names a specific tool. VERSION 0.4.0.
Results seen: n/a.
Consequences: (+) the skills reach any tool with a skills folder, through the same agent-driven install as the rules; (−) each machine still needs a person or agent session there to run it; the notebook was not reachable from this session.
Supersedes: —

## Decision 23 · 2026-11-23 · by: owner (request) + agent · `[parallel]` steps and tasks, run by sub-agents at the same time; VERSION 0.5.0
Context: the owner often sees agents run independent work one item after another. He asked for a way to find work that can run in parallel, mark it with a `[parallel]` tag in steps or tasks, and instructions to start a sub-agent per item and mark it done. Limits: the global file is at 20 lines and the method at 9 rules (Criterion 1), and nothing may name a tool.
Options: a tenth rule · a sentence in the "One task, the owner's pace" rule plus a procedure in the session routine.
Decision: the second. The rule (global and project) says to mark and run independent work at the same time and check each result. The session routine gives the four tests (no result needed from another item of the group, separate files, no approval in between, its own check), the grouping (consecutive tagged steps; an untagged step closes the group), the dispatch (one sub-agent per step, all at once, each told its step, check and files and not to commit; without sub-agents, parallel calls or back to back, said plainly), and the closing (the main agent checks, ticks and commits each step; at pace `step` a group is one approval). Parallel tasks need the owner's approval and get one branch, one working copy (`git worktree`) and one card each. The spec skeleton shows the tag. Source S70 (multi-agent research system): parallel sub-agents pay off on independent work and cost more tokens, so "when unsure, leave it untagged".
Results seen: n/a.
Consequences: (+) independent work no longer waits in line; the main agent stays the single place that verifies and commits, so the one-commit-per-verified-step trail holds; (−) more tokens per group; sub-agents writing in the same working copy rely on the separate-files test; the "one current task" rule now has an owner-approved exception.
Supersedes: —

## Decision 24 · 2026-11-29 · by: owner (approved: "apply these improvements", free to change anything if the new version is better) + agent · v0.6.0: understanding as a deliverable, seven rules
Context: as agents add code, the owner loses track of what each file is for and how the files connect, and cannot even ask what to delete. Storey (S72) names this cognitive debt (understanding lost in people) and intent debt (purpose not written down) and argues AI speeds both up; Sculley (S71) lists the system-level debts that grow with them (dead experimental code, patches on patches, unknown consumers, bundled changes, complexity for tiny gains). urutau covered intent and the honesty of claims, but nothing kept the owner's own understanding current, and the method was at its limits (9 rules, 20 global lines).
Options: add rules on top · merge rules to make room, then add one rule and fold the rest into the records and the routine.
Decision: merge, then add. New rule "Understanding is a deliverable": the owner must be able to explain what the work is for, how its parts connect and why each result is believed; the agent takes the rest only where an independent check would catch an error; the owner explains each closed task back. Map in `knowledge.md` (flow; per file or folder: why, reads → feeds, status that sets review depth); owner's prediction and complexity added on the experiment card; closing cleans up and records the owner's explanation; audit in the session routine (deletion as a claim that nothing changes). VERSION 0.6.0.
Where each v0.3.0 clause went: Evidence → kept, plus "never hide a failure behind a silent fallback" · Predict, then check → kept · Fixed target → merged into Predict, then check (same idea: what counts as success is fixed before results) · Push back with evidence → unchanged · One task, the owner's pace → kept, plus steps small enough to review and files added or deleted shown · Everything has a why → kept, plus options, "each one is a cost, so prefer deleting" and "a fix removes a named cause; a second patch on the same spot means stop" · Rivals and a fair baseline, Tries and experiments, Report every run → one rule, Tries and experiments, ~~every clause kept~~ (two narrowed clauses, see Decision 25), plus "take a bundle apart before crediting all of it"; "equivalence test" said in plain words; "called the holdout in data work" dropped (plain words; the example still uses the term) · Language + Plain words → one item · Reports → "starting a task or a session" (absorbs the session start's "say what you understood") · Why each file exists → the map, now including code files · Python convention → removed from the method (domain-neutral, Decision 17), kept in the global rules; ~~`INSTALL.md` puts uv commands in a Python project's section.~~ (wrong: "never `pip install`" was lost; see Decision 25)
Option not taken: recording the agent's tool and model in `by:` (S71 calls a changing upstream an unstable dependency) — ~~conflicts with no AI attribution~~ (reason restated in Decision 25); revisit if a model change is suspected of changing results.
Criterion 5 gains a fifth pilot criterion, owner's understanding (thresholds proposed by the agent; the owner may change them before the pilot starts).
Results seen: no (no pilot yet; only file sizes measured).
Consequences: (+) 7 rules instead of 9, global 19 lines; the owner's understanding is checked, not assumed; deletion has a safe path; (−) the method text grew from 1,060 to ~~1,292~~ words (after Decision 25: 1,372, `wc -w`); the owner spends a few lines per task; every remedy is untested until the pilot (S71 and S72 describe problems, not tested remedies).
Supersedes: the rules "Fixed target", "Rivals and a fair baseline" and "Report every run" as separate rules; the "Why each file exists" table; the planned `audit` procedure of Task 12.

## Decision 25 · 2026-11-29 · by: agent, within the owner-approved Decision 24 · Fixes from the independent review of Task 20
Context: an agent with no prior context read the diff from v0.3.0, the records and both papers (15 findings, none blocking; limits measured as met).
Decision: fixed — (1) "uv only; never `pip install`" had left the method: `INSTALL.md` now writes it into a Python project's Constraints. (2) A try "supports no claim" contradicted `[checked: Try n]`: a try again "records what was seen but supports no claim the work relies on". (3) "Before believing any effect, rule out the boring explanations" is general again, not only on the card. (4) Updating a project converts `spec.md` and `knowledge.md` only; `log.md` stays as written; the example's Experiment 1 is no longer back-filled. (5) The agent proposes an audit when the map has `?`, legacy or overdue rows; closing deletes one-offs due then. (6) Closing and audit cover options, flags and dependencies, not only files. (7) The task card has an optional owner's prediction; a miss is a gap the agent walks the owner through. (8) The audit also lists map rows whose file is gone and constraints or criteria with no check that still runs. (9) The owner explains back only tasks that changed something the work relies on (n/a otherwise), in the global rules too. (10) Sources toned down: "stop at a second patch" is an owner-preference heuristic, only analogous to S71's correction cascades; S72 says AI "weakens" the friction; inflated confidence is S74 reported by S72. (11) The owner's-understanding pilot criterion is pending the owner's explicit approval, as the Predict, then check rule requires, and gains a reasoning item (why one Known line drawn at random is believed). (13) Map: core files get a row, other code a folder row; a folder row counts at closing; the example's map no longer lists a `Makefile` before Task 4; the skeleton's step chain includes the map. (15) Plainer wording for "Understanding is a deliverable" (what to do when no check exists) and "test it with each part left out".
Not changed: (12) the agent's tool and model stay out of `by:` — `by: agent` names a role; naming the AI product in records is what the owner's no-attribution rule excludes; the owner can decide otherwise. (14) Limits are met by merging, not cutting: the method has 1,372 words and the global file 820 (v0.3.0: 1,060 and 636); the added text is the new content, and long rules may be followed less well (S33) — the pilot's upkeep criterion will show it. (8, part) Re-checking every Known line in each audit was left out as too costly.
Results seen: no.
Supersedes: the struck-through parts of Decision 24.

## Decision 26 · 2026-11-29 · by: owner · Shorter reports: no "How I know" section
Context: the owner found replies too long to follow; long replies add to what the owner must absorb (cognitive debt, S72) and raise trust without raising accuracy (S56).
Options: keep the three-part report · drop the "How I know" section and put each point's source inline.
Decision: reports fit in about ten lines, main point first; after a step: Result (each point with its source in a few words, or "assuming"), Files (added or deleted), Next (one step or one question); longer material goes into a file the report points to. The Evidence rule is unchanged: the source moves inline instead of into its own section. VERSION stays 0.6.0 (not yet released).
Results seen: n/a.
Consequences: (+) replies the owner can follow at a glance; (−) less room to explain how something was checked; the owner asks or opens the file when needed.
Supersedes: the report shape of Decision 16 as restated in v0.6.0.

## Decision 27 · 2026-11-29 · by: owner · Approve the owner's-understanding pilot criterion; close Task 20
Context: Decisions 24–25 proposed a fifth pilot criterion (the owner states the map's flow, the purpose of 5 files drawn at random and why one Known line is believed, without opening files). At closing, asked to explain the change back, the owner answered "I don't know, tell me"; the agent walked the owner through the rule; the owner replied "approve" and asked to merge, without writing the explanation.
Decision: the criterion is approved as proposed. Task 20 closes with the owner's explanation missing; this is recorded as an open question, not hidden.
Results seen: no (no pilot yet).
Consequences: (+) the pilot criteria are fixed before the pilot starts; (−) the first use of the new rule already shows the gap it targets, and closing without the explanation weakens it if it becomes the habit.
Supersedes: "pending the owner's explicit approval" in Decision 25.

## Decision 28 · 2026-11-29 · by: owner (request: "update main with this new version") + agent · Merge two parallel lines of work; VERSION 0.6.0
Context: Task 20 was built from commit 273b041 while another session had already pushed Tasks 18–19 (optional `skills/`, `[parallel]` steps), Decisions 21–23, source S70 and VERSION 0.5.0 to `master`; both used the same numbers.
Decision: the unmerged work was renumbered before the merge — its Task 18 → Task 20, Decisions 21–24 → 24–27, sources S70–S76 → S71–S77, VERSION → 0.6.0; the branch name and its commit messages keep "Task 18" (already pushed, not rewritten). Content joined, nothing dropped: the `[parallel]` sentence is appended to the rewritten "One task, the owner's pace" rule; the parallel-work bullet sits in the session routine, now with "update the map"; `skills/` is a row of the map; Criteria 5 (five pilot criteria) and 6 (skills) both stand; the skills task stays current; the skills card gains the new closing fields.
Results seen: n/a.
Consequences: (+) both lines are in one version; limits hold (7 rules, global 19 lines, method + example section 10,512 bytes); (−) the method has 1,658 words, mostly from the parallel-work bullet, so a simplification pass is due; running work in parallel produces more output at once, which the owner must still be able to review (one report per group).
Supersedes: —

## Decision 29 · 2026-11-29 · by: owner (request) + agent · One job per record file; VERSION 0.7.0
Context: `knowledge.md` kept struck-through lines, so it grew like a second log; open questions sat in both `spec.md` and `knowledge.md`. Decision: `spec.md` = what we want and are doing (questions only for the owner); `knowledge.md` = what we believe now (Known · Open · Dead ends · Map), lines that no longer hold replaced or deleted, ~30 lines per section, trimmed by the audit; `log.md` = what happened, the only append-only file, Decisions about five lines. Here: 2 open questions duplicated Open lines and were deleted, 3 moved to Open (one merged into an existing line), the struck line deleted, the vocabulary legend moved from `spec.md` to the `log.md` header. Results seen: `spec.md` 1,777 → 1,482 words, `knowledge.md` 1,297 → 1,364 (it received the moved lines), method 1,658 → 1,733.
Consequences: (+) each fact has one home; (−) old text of a belief is only in git. Supersedes: "superseded lines are struck through, never deleted" for `knowledge.md`.

## Decision 30 · 2026-11-29 · by: owner (request: "resolve the earlier commits") · Remove the AI author from the whole history
Context: 9 commits (4 from 2026-10-26, 5 from 2026-11-23) had `Claude <noreply@anthropic.com>` as author and committer, against the no-AI-attribution rule. Decision: rewrite author and committer of those commits to the owner on every branch and the tag `v0.1.0` (`git filter-branch --env-filter`); file contents unchanged (same tree for every ref); force-push. Commit IDs changed; read older entries through this table, after Decision 20's: eb4a983 → 9457bda (v0.1.0) · 304055c → 79c5f94 · f5c1624 → af3f94a · 8f64f1d → afb043a · 273b041 → 4db9aaa. `spec.md` and `knowledge.md` use the new IDs. Results seen: n/a.
Consequences: (+) no AI author in the history; (−) GitHub keeps the old commits on the pages of pull requests #1–#4; a backup bundle of all refs before the rewrite was kept outside the repo. Supersedes: —

## Decision 31 · 2026-11-29 · by: owner (request) + agent · Simpler method; the owner's explanation as alignment; VERSION 0.8.0
Context: the method had 1,733 words; the owner said the explanation at closing aligns two understandings (a difference can mean the agent did something it should not have, or the owner had not considered something) and that the method must work on the work PC (Devin and Claude). Decision: "Understanding is a deliverable" becomes "Shared understanding" (agree; explain back one question at a time; settle each difference with the owner); the card's "Gaps" becomes "Differences"; wording tightened; card-only details (kept-apart cases and every look logged, bundle left-out test) moved from the rule to the experiment card; the parallel bullet no longer repeats the rule's test; "no AI as commit author" added. Tool-agnostic grep of `global/`, `project/`, `INSTALL.md`, `skills/`: clean. Results seen: 1,555 words (−10%, predicted −15%: missed).
Consequences: (+) shorter; the explanation is no longer framed as the owner's error; (−) no independent review this time (session out of tokens): the owner or a fresh agent should check no practice was lost. Supersedes: the rule name and the "Gaps" field of Decisions 24–27.

## Decision 32 · 2026-12-30 · by: owner (request) + agent (wording, awaiting the owner's approval) · Method updated from the owner's guide and new evidence; review routine; VERSION 0.9.0
Context: the owner asked to update the method from their guide (kept outside the repo) and current best practice, and to have it evolve by looking for new references and updating the known ones. Options: add rules · edit the seven rules and the records, with the routine in its own file · put the routine in the method. Decision: the second (projects do not need to carry the routine).
Rules: Evidence — which run a number comes from, a changed number is a possible error, what exists outranks an outdated text and the conflict is reported (S78, S79, S81) · Predict, then check — smallest case first, a check must be able to fail (S80) · Push back — strongest version first, an agent's review never replaces checks (S88) · One task — stay in scope (S82), no pace or passing check gives permission (S83), parallel only when each piece is long enough (S90, S91; this narrows the owner's request in Decision 23) · Everything has a why — reuse first · Tries — `Exploring:` tasks. Records: What I understand, Delivery, Scope line; the card's `Files:` line is gone (reports, the map and Delivery hold it). Session: checks once at the start, re-read after a long stretch, `urutau:` lines, wider audit. `EVOLVE.md` and the Reviews table: first review done, next due 2027-03-30.
Results seen: n/a (no test of the effect of the new wording). Size: method 1,555 → 1,886 words, counted as in Decision 31 (the card's 1,536 came from another locale of `wc`); predicted at most 1,700: missed, 11,775 bytes with the example's project section (limit 14,336); global 19 lines; 7 rules.
Consequences: (+) the most measured harm found, following an outdated text, is now covered; the method has a dated way to change; (−) longer text; most new sources are preprints read in part; no independent review yet. Not built: the hooks and the skills of the guide (Tasks 25 and 26).
Supersedes: "never one after another" in Decision 23; the `Files:` line of Decision 24.

## Delivery 1 · 2026-12-30 · by: agent · v0.9.0 on the branch `claude/keen-cerf-kkx8lc`, for the owner to review (Task 23)
Changed: rules, record formats, session routine, sources and the review routine (Decision 32) · added `EVOLVE.md` · nothing deleted
Checked: limits, same rule text in both rule files, every cited source exists, no tool or skill named in the method, no HTML in the repo, log only appended, at e1a6240; every number in the rows S46, S47 and S78–S103 found in the text of its source
Not checked: the effect of the new wording on an agent (Task 24); S104–S106, read by a sub-agent, were not compared again with their pages; most new papers read in part (Depth in `SCIENCE.md`)
Needs you: approve the wording, above all the parallel-work condition, and answer the questions in `spec.md`; nothing is merged and no project was updated
Review: none yet

## Decision 33 · 2026-12-31 · by: owner ("aprovo a mudança no trabalho em paralelo, pode abrir o PR") · Parallel work only when each piece is long enough; open the pull request for v0.9.0
Context: Decision 32 narrowed the owner's earlier request ("never one after another", Decision 23) because of S90 and S91. Options: keep the condition · go back to the earlier rule. Decision: keep it, and open the pull request; merging stays with the owner. Results seen: n/a.
Consequences: (+) the only contradicted rule is settled by the owner; (−) "long enough" is a judgment, with no threshold: the pilot will show whether it is clear. Still open: the rest of the v0.9.0 wording, the owner's explanation and the review interval. Supersedes: "awaiting the owner's approval" in Decision 32, for parallel work only.

## Decision 34 · 2026-12-31 · by: owner ("quero que tire essa parte de descrever com as próprias palavras [...] essa verificação só atrapalha") + agent (wording) · Show the work as a picture and by stages; never ask the owner to explain it back; VERSION stays 0.9.0 (not merged yet)
Context: the owner understands by seeing and by stages, and the explanation back only got in the way. Options: make it optional · remove it. Decision: remove it everywhere — the rule, the task card (now `Shown to the owner`), What I understand, the setup step, the owner's-understanding check of the pilot (Criterion 5 keeps four) and the reading "a miss shows a gap" of the owner's prediction, now optional. In its place: a picture of the whole drawn from the files, then one part at a time; the owner's yes after seeing it is the agreement.
Results seen: no (no pilot yet). Evidence: S110 supports stages; S111 says explaining yourself also helps; both seen only as search excerpts.
Consequences: (+) fits how the owner learns; closing a task no longer waits for a text; (−) a wrong picture in the owner's head shows only if the owner points it out, and nothing in the pilot measures the owner's understanding now.
Supersedes: the owner's explanation of Decisions 24, 25 and 31; the pilot check of Decision 27; What I understand in Decision 32; "the owner's explanation" as open in Decision 33.

## Decision 35 · 2026-12-31 · by: owner ("não um repositório X desconhecido [...] de preferência, né, quando você tem base em papers, trabalhos, ou repositórios de grandes empresas ou de pesquisadores importantes") + agent (wording) · Weigh sources also by who stands behind them; mark the weak ones
Context: the review routine weighed sources by type of study only. Options: remove the sources by unknown authors · keep and mark them, and never let one carry a rule or a wording alone. Decision: the second, because some of them argue against parts of this method, and dropping them would hide that. The criterion is in `EVOLVE.md`, step 3.
Results seen: yes, the sources had been read. Marked weak: S33, S88, S89, S93, S94; the owner was first told of four, and S33 was found when the title pages were checked. "Critical rules first" and "re-read the rules after a long stretch" are now owner-preference: only a weak source supported each.
Consequences: (+) it is visible how much each rule rests on; (−) who signs a paper is a rough sign of quality, not proof; most other 2026 sources are preprints too, and their citations were not checked. No text in `global/`, `project/` or `INSTALL.md` changes, so `VERSION` stays 0.9.0.

## Delivery 2 · 2026-12-31 · by: agent · v0.9.0 merged into `master`, at the owner's word ("Sim", to merging it as it was) (Task 23)
Changed since Delivery 1: the work is shown as a picture and by stages, with no explaining back (Decision 34) · the graph in `README.md` · after the merge, on its own pull request: the source criterion and the weak marks (Decision 35) · added `assets/method-graph.svg` · nothing deleted
Checked: at the merge b805d2b the files of `master` are the same as those of the reviewed branch (277babf); the limits, the same rule text in both rule files and every cited source, by script; the graph rendered with two sets of fonts
Not checked: the effect of the new wording on an agent (Task 24); citation counts of the sources; the README opened in a browser on its site
Needs you: update each project and the global rules on your machines (`INSTALL.md`); say whether a review every three months is right and should be scheduled
Review: none by an agent with no prior context
