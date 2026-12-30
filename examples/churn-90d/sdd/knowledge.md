# Knowledge — churn-90d

## What I understand
We rank customers so the retention team spends its discounts on the ones most likely to leave. Today it only looks at who has not logged in for 21 days. The model reads the same events and has to beat that rule by 5 points on months nobody has touched, or it is not worth keeping. I am still not sure why the ticket dates arrive late.

## Known
- The "no login in 21 days" rule reaches 0.212 ± 0.011 top-decile precision on 2025 data [checked: Experiment 1] — 2026-10-12
- Leakage often explains gains of complex models over simple baselines [source: Kapoor & Narayanan 2023] — 2026-10-05
- `events.login` logging did not change in 2025 (counts per day flat) [checked: Try 3] — 2026-10-07

## Open
- 2024–2026 behaviour is stable enough to train on (no product change) — would be checked by: per-quarter error on validation
- Reactivated accounts behave like new accounts — would be checked by: a try comparing precision for each group on validation
- `last_ticket_date` is filled after cancellation for 18% of churners; why the ticket system writes it late is unexplained (seen in: Try 4) — would be checked by: asking the ticket system's owner
- Churn rate drops 40% in December 2025 only, unexplained (seen in: Try 2) — would be checked by: the owner's answer below

## Dead ends
| What | Verdict | Why (1 line) | Evidence | Worth retrying if |
|---|---|---|---|---|
| `last_ticket_date`, `days_to_renewal` features | abandoned | written after the cancel request (leakage) | Try 4 | renewal date becomes available before the request |
| Deep tabular net | dropped after a try | 3 seeds: −1.1 pp ± 0.9 vs GBM at equal budget | Try 6 | > 5× more training data |
| 3 notebooks in `notebooks/` (e.g. `scratch_2025.ipynb`) | deleted after an audit | one-off exploration, nothing imports it, code tests unchanged | Decision 2, commit 7c1d0e4 | `git show 7c1d0e4^:notebooks/scratch_2025.ipynb` |

## Map
Flow: `data/raw/` → `churn/features.py` → `churn/rule.py` (baseline) and `churn/train.py` (GBM) → `churn/evaluate.py` → `results/`.

| Path | Why it exists | Reads → feeds | Status |
|---|---|---|---|
| `data/raw/` | immutable source extracts, hashes in `SHA256SUMS` | — → `churn/features.py` | core |
| `data/holdout/` | test period kept untouched for Criterion 1 | — → `churn/evaluate.py` (one logged look) | core |
| `churn/features.py` | features from events before the scoring date only | `data/raw/` → rule, train | core |
| `churn/rule.py` | the "no login in 21 days" baseline (Experiment 1) | features → evaluate | core |
| `churn/train.py` | GBM within the search space and budget of `configs/gbm.yaml` | features, `configs/gbm.yaml` → evaluate | core |
| `configs/gbm.yaml` | search space and budget of Experiment 2 | — → train | core |
| `churn/evaluate.py` | top-decile precision and the paired bootstrap of the gain | rule, train, `data/holdout/` → `results/` | core |
| `churn/checks/leakage.py` | fails if a feature is written after the scoring date (Task 2) | features → code tests | support |
| `results/` | outputs of `make results`; regenerated, never edited | evaluate → reports | support |
| `notebooks/ticket_timing.ipynb` | the look at ticket timestamps behind Try 4 (added in Task 2) | `data/raw/` → nothing | one-off: delete when Task 3 closes |
