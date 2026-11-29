---
id: "0217"
title: Classify every sweep failure and list upstream-bug candidates
status: todo
milestone: M24
depends: []
---

## Goal

The corpus sweep acts as Blast's own review: every failed command has an
owner (Blast, the platform, the sandbox, or the extension upstream), and
`compat/SWEEP.md` lists the failures that look like real extension bugs.

## Context

- Raycast's review approves an extension inside Raycast only; the sweep is
  what says it works in Blast. See README "Relationship to Raycast and Alfred".
- Sweep code: `scripts/corpus/sweep.ts`, `sweep-command.ts`, `sweep-run.ts`;
  report: `compat/SWEEP.md` and `compat/sweep.json` (generated, never edit).
- Today outcomes are mechanical (`crashed`, `bundle-failed`, `network`, …) and
  "Failure causes" is a frequency list. ~490 of 5,759 commands do not render.
- Known misclassification (PLAN.md "Later"): upstream 401/403/502 with
  placeholder preferences is reported as a Blast failure instead of
  needs-credentials. Fix it here.

## Acceptance

- [ ] Every non-rendered command record carries an `owner` of `blast`,
      `platform` (native modules, macOS-only), `sandbox` (capability or network
      denials by design), `credentials`, or `upstream`, assigned by tested
      rules in `scripts/corpus/`, not by hand.
- [ ] `compat/SWEEP.md` gains a per-owner table and an "Upstream candidates"
      section listing extension, command and cause for `owner: upstream`.
- [ ] The 401/403/502-with-placeholder case classifies as `credentials`.
- [ ] Rule tests in `scripts/corpus/sweep.test.ts` cover each owner.
- [ ] `bun run verify` passes.

## Out of scope

- Fixing the `blast`-owned failures (follow-up tasks per cause).
- Filing upstream issues or PRs; the orchestrator does that after review.
- Running the sweep with network access.

## Handoff

```
Branch/commit:
Verify:
Done:
Not done / risks:
```
