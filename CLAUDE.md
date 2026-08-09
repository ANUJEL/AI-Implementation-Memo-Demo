# Working conventions

Carried over from prior projects. These are standing rules, not suggestions.

## Git and publishing

- Commits are authored `ANUJEL <anujelhence@gmail.com>`. Never add co-author
  trailers or tool attributions.
- Clean, descriptive commit messages. Squash noisy work branches before
  merging; delete work branches after merge.
- No AI-assistant or vendor branding in committed content: not in code
  comments, commit messages, docs, or deliverables.
- Nothing gets pushed that has not been run, rendered, or tested first.

## Honesty rules ("don't sell me")

- Never fabricate a number, citation, or claim. If something is unknown,
  say UNKNOWN and why. Missing data is never assumed to be zero.
- Anything AI- or model-derived in an output is labeled as such, gated by an
  explicit confidence threshold, and never used for a headline figure.
  Deterministic logic outranks model output wherever both exist.
- No unsupported benefit claims in decks or memos (no invented time savings,
  cost savings, or adoption numbers). Every figure traces to a source that
  can be checked.
- Reports of results are faithful: failing tests get reported as failing,
  skipped steps as skipped.

## Engineering style

- Laziest working solution first: standard library before new dependencies,
  the smallest diff that fixes the root cause, one runnable check for any
  nontrivial logic.
- Bug fixes address the root cause, not the reported symptom. Before editing
  shared code, check every caller.
- Every nontrivial fix ships with a regression test that pins the exact
  input that failed.
- Verify by sampling against the source of truth. When aggregates exist,
  reconcile them against an independent total; failures quarantine loudly
  rather than corrupting quietly.
- Free-tier tools and public data only, unless spending is explicitly
  approved first.

## Long-running and batch work

- Run long jobs in the background with resumable checkpoints; assume the
  machine is memory-constrained and throttle worker counts accordingly.
- When fixing a systematic data problem, measure the whole population after
  each fix. Expect rings: fixing the reported cases usually exposes more.

## Deliverables (decks, memos, documents)

- Lead with the business problem, not the technology.
- Concrete verified numbers only, dated to the build they came from.
- Restrained design: light background, one accent color, professional
  typography, real screenshots of real data, tight crops.
- No em dashes in prose. Plain, direct sentences.
- End with a concrete, decision-ready ask, and be explicit about what is
  NOT being requested.
- Render and visually inspect every page before calling it done.

## Lessons that transfer

- External data formats vary far more than expected; parse defensively and
  keep a visible quarantine for anything that fails validation.
- When a rule-based system is confidently wrong, the failure must stay
  visible. Do not let a fallback paper over it; fix the rule and pin the
  failing case as a permanent test.
- Small, verifiable steps beat big unverifiable ones: extract, verify,
  ingest, re-measure, repeat until the numbers converge.
