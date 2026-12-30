# Log — {{PROJECT}}
<!-- What happened, in order: the only append-only file, newest at the bottom. Correct with ~~strikethrough~~ plus a new entry; never delete. by: owner | agent. Try, Experiment, Decision and Delivery each count from 1. -->

<!-- Try: one line; it records what was seen and supports no claim (rule: Tries and experiments).
## Try 1 · <date> · by: <who> · <tried> → expected: <...> → got: <...> → next: <...>
-->

<!-- Experiment: commit the card BEFORE running; fill Result and Verdict in a later commit.
## Experiment 1 · <date> · by: <who> · <title>
Question:
Rival explanations: our idea … | no effect (baseline) … | boring ones: bug, answer leaking into the check, quirk of the chosen cases, chance | for a bundle of changes: which part did it (test it with each part left out)
Fails if: <for each explanation, the result that rules it out>
Owner's prediction: <written by the owner before the run; a miss shows a gap in the owner's picture of the work>
Plan: cases used (not used to form the idea: kept apart for the final check, or a fresh repetition; every look at kept-apart cases logged) · what was already seen · baseline reproduced? · number of runs or cases · effort budget (e.g. tuning trials) · complexity added (files, options, dependencies) · smallest effect that matters, weighed against that complexity, and decision rule
Card committed at: <commit>
Result: effect with its uncertainty vs the baseline, all runs, each number with the run or output it comes from
Verdict: supported | refuted | inconclusive
Reviewed by: <owner or an agent with no prior context>
-->

<!-- Decision: about five lines; details live in the commits.
## Decision 1 · <date> · by: <who> · <decision>
Context · Options · Decision · Results seen: yes | no | n/a · Consequences (+/−) · Supersedes
-->

<!-- Delivery: when a result will be used outside its task (handed over, published, merged). What changes after the checked commit is unchecked again.
## Delivery 1 · <date> · by: <who> · <what was delivered> (Task n)
Changed: <what is different now> · files added · files deleted
Checked: <check → output> at <commit>
Not checked: <what was left out, and the risk that remains>
Needs you: <the decision or action only the owner can take, or nothing>
Review: <the owner or an agent with no prior context: what it found and what was done about it, or none>
-->
