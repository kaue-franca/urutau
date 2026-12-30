# urutau
A short method for working with AI agents on any project, based on the scientific method and independent of the agent tool. The agent keeps what was checked apart from what is assumed, predicts before it acts, tests an idea before relying on it, keeps the owner able to explain and judge the work, explains itself in plain words, and leaves records the next session can trust. The method itself is reviewed against new evidence from time to time; the next date is at the top of `SCIENCE.md`.

The method is plain Markdown read through `AGENTS.md`. To install or set it up, ask an agent to follow `INSTALL.md` from this repository.

## What is here
| Path | What it is |
|---|---|
| `global/AGENTS.md` | Rules for every session on a machine: the rules, conventions, communication. |
| `project/` | What a project receives: `method.md` (the same rules plus the experiment rule, communication, the `sdd/` routine), the project section `AGENTS.md`, and the three `sdd/` files. |
| `INSTALL.md` | Steps for the agent that installs urutau on a machine, or sets it up, updates or removes it in a project. |
| `EVOLVE.md` | How the method keeps up with best practice: when to review it, how to update the known sources and look for new ones, and how a finding becomes a change the owner approves. |
| `examples/churn-90d/` | A filled, fictional project to learn the format from. |
| `SCIENCE.md` | Why each rule exists, the sources behind it, the date of the next review and what past reviews found. |
| `skills/` | Optional skills outside the method, in the open SKILL.md format: `exec-deck` (executive decks with data storytelling) and `academic-writing` (papers and academic talks), both in LaTeX, with templates in each skill's `assets/`. Install them by asking an agent to follow `INSTALL.md`. |
| `sdd/` | This repository's own records: urutau is built with its own method. |

## A project's records (`sdd/`)
Each file has one job:
- `spec.md`, what we want and what we are doing: the question, the success criteria, the one current task in detail, next and done tasks in one line each, questions waiting for the owner.
- `knowledge.md`, what we believe now: what the owner understands, in the owner's own words, what is known (with evidence), what is open (assumed or unexplained), dead ends, and the map of how the files fit together. Lines that no longer hold are replaced, not kept.
- `log.md`, what happened: an append-only record of tries, experiments, decisions and deliveries (what changed, what was checked and what was not).

Version: `VERSION`. History: git tags and the decisions in `sdd/log.md`.
