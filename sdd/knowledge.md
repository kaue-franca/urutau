# Knowledge — urutau
<!-- Source numbers (S31 …) point to the Sources table in SCIENCE.md. Old log IDs (EXPL-001, DEC-013) are kept as written in log.md. -->

## Known
- An outdated instruction file is worse than none: agents followed it against the code in 90.1% of choices, and one sentence giving the code precedence turned that into 91.4% for the code [source: S78, S79] — 2026-12-30
- Parallel sub-agents cost 1.4–3.3 times the tokens and rarely finish first; the gain is on large tasks, not on short ones [source: S90, S91] — 2026-12-30
- An agent's review finds only part of the errors (F1 under 30% on planted errors), and repeating it in the same session does not help; one small study by one author [source: S88, weak] — 2026-12-30
- With AI help people learned less of a new library (quiz −15.4%, 52 people, randomized), unless they asked for explanations (small groups) [source: S85] — 2026-12-30
- The "7%" in S31's introduction is relative (61.95 vs 57.77, 4.2 points), so it agrees with its results section [checked: computed from Table 5 of v3, 2026-12-30] — 2026-12-30
- Context files did not significantly improve coding-task success; developer-written files +2.4% (not significant), cost up to +19% [source: S31] — 2026-10-26
- Instruction-following drops with instruction count; early instructions are favoured; failures are mostly silent omissions [source: S33, weak]; with a single simple instruction, file size and position made no detectable difference [source: S93, weak] — 2026-12-30
- Claude Code strips block-level HTML comments from CLAUDE.md before injecting it [source: S29] — 2026-10-26
- Codex and Devin document no `@` import syntax; their AGENTS.md must be self-contained [source: S30, S54] — 2026-11-22
- Claude Code loads `@` imports from `~/.claude/CLAUDE.md` without a prompt, and nested project imports (`CLAUDE.md` → `@AGENTS.md` → `@<file>`) [checked: fresh-HOME test 2026-10-26; EXPL-001 in log.md] — 2026-11-22
- Claude Code resolves an `@path` relative to the file that contains it [source: S29, read by a reviewer agent 2026-11-22] — 2026-11-22
- uv ignores `pip.conf`; it uses `UV_DEFAULT_INDEX`, `HTTPS_PROXY`, `UV_SYSTEM_CERTS`, `SSL_CERT_FILE`, and downloads Python from GitHub unless told otherwise [source: docs.astral.sh/uv, read by a reviewer agent] — 2026-11-22
- The global rules are installed on the owner's personal notebook: `~/.claude/CLAUDE.md` imports `global/AGENTS.md` and `~/.codex/AGENTS.md` links to it; the old setup-skill link was removed [checked: `ls -la` and file contents, 2026-11-29] — 2026-11-29
- Jargon makes text harder to process and definitions do not fully undo it; made-up acronyms are rarely shared vocabulary [source: S59, S60] — 2026-11-22
- Restating the task before acting (read-back, receiver's summary) reduced errors in clinical studies, none randomized [source: S64, S65] — 2026-11-22
- Users over-trust confident AI answers, more so when they are long; first-person uncertainty reduces over-reliance [source: S56, S58] — 2026-11-22
- In ML systems, debt hides at system level (entanglement, correction cascades, undeclared consumers, data dependencies, pipeline jungles, dead experimental codepaths, configuration) where code-level practice misses it; an experience report with no measurement [source: S71] — 2026-11-29
- Storey proposes three interacting debts — technical (code), cognitive (people), intent (artifacts) — argues AI speeds up the last two, and names unexpected results as a sign of cognitive debt; a position paper that tests no remedy [source: S72] — 2026-11-29
- Devin CLI loads skills from `.agents/skills/` and `~/.agents/skills/` (also `.devin/skills/`, `~/.config/devin/skills/`), in the SKILL.md format [source: docs.devin.ai/cli/extensibility/skills, read 2026-11-23] — 2026-11-23
- Moloch v0.1.0 (TeX Live 2023, Ubuntu 24.04 packages) reports `Overfull \vbox (15.6pt too high)` on the Beamer title page even in a one-line document, in 16:9 and 4:3 [checked: minimal document built with lualatex, 2026-11-23] — 2026-11-23
- In Beamer, `\item <text>` is read as an overlay specification and the item is never shown [checked: rendered pages of the deck template, 2026-11-23] — 2026-11-23

## Open
- The wording of v0.9.0 changes what an agent does on the owner's work (outdated text, checks that can fail, scope, review) — would be checked by: the same small tasks in fresh sessions with the old and the new text
- Written specs may not reduce defects (S109, title only, not read), which would weaken the case for the task card — would be checked by: reading it
- A short, hand-written instruction file loaded in every session changes agent behaviour enough to matter for this method — would be checked by: the pilot (Criterion 5)
- Codex loads `~/.codex/AGENTS.md` (masked by `AGENTS.override.md`) — would be checked by: a Codex session on this notebook
- Devin CLI loads `~/.config/devin/AGENTS.md` as global rules (docs also name `~/.devin/global_rules.md`) — would be checked by: Criterion 4 on the work PC
- Short reports (understood → result with inline sources → files → next, about ten lines) are easier to follow than the v0.4 draft's three-part shape without losing evidence — would be checked by: the owner's rating in the pilot (upkeep criterion)
- A picture of the whole and a walk through it by stages keep the owner's understanding current at a cost the owner accepts — would be checked by: the pilot (upkeep criterion)
- Explaining something yourself may teach more than being shown it (S76, S77, S111, none read), against the owner's choice in Decision 34 — would be checked by: reading them, if the owner's picture of the work falls behind
- Agents tend to patch symptoms and to add rather than remove — would be checked by: counting second patches on one spot and files added vs deleted per task in the pilot
- With the project inside the session scratchpad (`/tmp/claude-1000/…`), Claude Code loaded no project CLAUDE.md at all, unexplained (seen in: EXPL-001 in log.md) — would be checked by: the same test with the project outside `/tmp`
- Moloch 2.x (TeX Live 2025 or later) no longer has the title-page Overfull — would be checked by: building the templates on the owner's notebook

## Dead ends
| What | Verdict | Why (1 line) | Evidence | Worth retrying if |
|---|---|---|---|---|
| v0 `status.md` | superseded | owner wants exactly three files; current task lives in `spec.md` | DEC-012 | cold start fails because the task card is hard to find |
| v0.1 `.urutau/` copy loaded by `@.urutau/AGENTS.md` | superseded | Devin and Codex do not follow `@` imports | DEC-013 | every tool the owner uses supports imports |
| v0.1 split rules G1–G6 / R1–R15 | superseded | the two lists restated each other (~80 lines of overlap) | DEC-013 | — |
| Rule numbers U1–U9 and coined codes (SC, TEST, TRY, H0/H1, M, L, E) | replaced by names | the owner could not follow replies full of codes | Decision 16 | — |
| `project/modules/ml.md`, `rl.md` | removed | the method must work for any project; domain checklists become the owner's own skills | Decision 17 | a domain recurs across projects: `git show v0.1.0:modules/ml.md` for the v0.1 text; the v0.2 text is in commit af3f94a |
| Asking the owner to explain the work back (at closing, What I understand, the pilot check) | removed | it gets in the owner's way: the owner understands by seeing and by stages | Decision 34; at the first closing (Task 20) an open request got "I don't know" | the owner asks for it |
| Agent's tool and model in `by:` | not adopted | `by: agent` names a role; naming the AI product is what the no-attribution rule excludes | Decision 24 | a model change is suspected of changing results |
| `scripts/` (install, setup, check), `skills/urutau-setup/`, `project/CLAUDE.md` | removed | tied to specific tools and out of date; an agent follows `INSTALL.md` instead | Decision 18 | `git show afb043a:<path>` |
| `PLAN.md`, `REFERENCES.md`, `references/`, `guide/index.html`, `CHANGELOG.md` | removed | v0 build history; `SCIENCE.md`, `sdd/log.md` and git tags hold what is still needed | Decision 17 | `git show v0.1.0:<path>` |

## Map
Flow (picture: `assets/method-graph.svg`): sources in `SCIENCE.md` → the rules in `project/method.md` → the same rules minus the experiment rule in `global/AGENTS.md`; `EVOLVE.md` brings new evidence back into `SCIENCE.md` and the rules; `INSTALL.md` links `global/` on a machine and copies `project/` into a project; `examples/` shows a filled project; `sdd/` records this repo's own work.

| Path | Why it exists | Reads → feeds | Status |
|---|---|---|---|
| `project/method.md` | the method a project receives | `SCIENCE.md` → a project's `AGENTS.md` block (via `INSTALL.md`) | core |
| `project/AGENTS.md`, `project/sdd/` | skeletons of the project section and of the three records | the formats in `method.md` → a project's `AGENTS.md` and `sdd/` | core |
| `global/AGENTS.md` | rules for every session on a machine | the rules in `method.md` → each tool's user-level instruction file | core |
| `INSTALL.md` | install, setup, update and removal steps for any agent | `global/`, `project/`, `VERSION` → a machine or a project | core |
| `SCIENCE.md` | why each rule exists and its sources (Criterion 2) | sources → the rules | core |
| `EVOLVE.md` | how the method is reviewed: when, known sources, new ones, how a finding becomes a change | `SCIENCE.md`, `sdd/`, `urutau:` lines of projects → `SCIENCE.md`, the rules | core |
| `sdd/` | this repo's own records | → every session here | core |
| `skills/` | optional catalog of self-contained skills outside the method; each skill keeps its own sources (Decision 21, Criterion 6) | — → each tool's skills folder (via `INSTALL.md`) | support |
| `examples/churn-90d/` | a filled project to learn the format from | the skeletons → readers | support |
| `assets/method-graph.svg` | the whole method in one picture; changes with a rule name, a session step, a record or the review | `method.md`, `EVOLVE.md` → `README.md` | support |
| `README.md` | entry point for people | → readers | support |
| `AGENTS.md`, `CLAUDE.md` | instructions for developing this repo; one-line pointer for the tool used here (`INSTALL.md` setup step 3) | → agents working here | support |
| `VERSION` | version stamped into installs | → `INSTALL.md`, the method and global headers | support |
| `LICENSE`, `.gitignore` | license; ignored files | — | support |
