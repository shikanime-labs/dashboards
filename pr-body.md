# Why

The halogen head-off fraction panel merged in PR 116 is withdrawn together with the exporter it scrapes, which is being reverted in manifests in PR 4181.

## What

Exact revert of the PR 116 merge 16fca7d1:

- removes the head-off row and its bargauge panel from the halogen dashboard
- restores the dashboard model version before the head-off panel

## Verification

The reverse diff is byte-exact against the forward diff of PR 116: one file, one insertion and 70 deletions. Verified via tree restore from the reverted merge parent and stat comparison.

## References

Related: https://github.com/shikanime-labs/dashboards/pull/116
