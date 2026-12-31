# Knowledge — {{PROJECT}}
<!-- What we believe now, kept apart from what we only assume (rule: Evidence). Every Known line carries [checked: <commit | Experiment n | Try n | output>] or [source: <reference>]. A line that no longer holds is replaced or deleted: the log keeps what changed it, git keeps the old text. Each section stays near 30 lines: merge or delete before adding. -->

## Known
<!-- - <claim> [checked: Experiment 1] — <date> -->

## Open
<!-- Assumed, or seen but not explained yet. - <assumption | observation (seen in: Try n)> — would be checked by: <experiment or observation>. Lines starting with `urutau:` record where the method got in the way or missed an error. -->

## Dead ends
<!-- Refuted or abandoned ideas and tasks, and deleted code (rule: Tries and experiments). -->
| What | Verdict | Why (1 line) | Evidence | Worth retrying if |
|---|---|---|---|---|

## Map
<!-- How the work fits together (rule: Shared understanding). First the flow as a small diagram or one line (what the owner looks at first), then one row per core file and one per folder for the rest (code included; code files also keep their own `Why:` line). Update it in the same commit that adds, moves or deletes a file.
     Status sets how deeply the owner reviews it: core — shown to the owner part by part, and its changes reviewed closely · support — the owner knows its purpose, what it reads and what it feeds · one-off — has a removal date or task · legacy or ? — the next audit decides. -->
Flow: <source → step → output; a diagram in a text format once it has branches>

| Path | Why it exists | Reads → feeds | Status |
|---|---|---|---|
