# retrigger-pipeline-repro

Own-repo reproduction of the approval-gate behavior of gVisor's
`retrigger_pipeline` workflow, added in gvisor/gvisor commit
4414bf8d4c2f205f5cddb38dd2f1853133bfdfc0 (PR #17837), for security research
(Google OSS supply-chain watch, candidate A-4).

- `.github/workflows/retrigger_pipeline.js` is byte-identical to the gVisor
  original (md5 `9d2668a04bbb3fc7aab757bb68fd20c7`).
- `.github/workflows/retrigger_pipeline.yml` differs from the original only
  in: (a) the job guard names this repository instead of `gvisor/gvisor`;
  (b) the github-script step has `id: retrigger`; (c) an appended repro-only
  observer step comments the retrigger step's outcome on the PR. The same
  pinned action SHAs as the original are kept.
- `.github/workflows/bot-approve.yml` is a repro-only helper that lets
  `github-actions[bot]` (a non-maintainer identity, author_association
  NONE) approve the PR head, standing in for an arbitrary external
  approver.
- No Buildkite token is configured in this repo, so when the approval gate
  passes, the script fails with `buildkiteToken is not set.` — that failure
  is the gate-passed signal. Nothing here contacts Buildkite or gVisor.
