---
{
  "schema": "wellmanifest.docs/document/v1",
  "id": "declarative-registry-dsl-and-ci-refresh",
  "kind": "decision",
  "version": 1,
  "title": "Declarative registry Rules DSL, SHA-256 cached compilation, and CI-driven refresh",
  "status": "accepted",
  "owner": "wellmanifest/merge",
  "scope": "repository",
  "created": "2026-12-13",
  "updated": "2026-12-13",
  "review_after": "2027-01-13",
  "source_revision": "4360cef1f329d96afa4df2784f5a9e8a28d05a37",
  "affected_repositories": [
    "wellmanifest/merge"
  ],
  "evidence": [
    "repo://wellmanifest/merge/docs/AUTONOMOUS_MERGE.md",
    "repo://wellmanifest/merge/docs/decisions/account-scoped-registry-admission.md",
    "https://github.com/subactor/validator-agent/pull/992",
    "https://github.com/subactor/validator-agent/pull/993",
    "https://github.com/subactor/validator-agent/pull/994"
  ]
}
---

# Declarative registry Rules DSL, SHA-256 cached compilation, and CI-driven refresh

<!-- docs:section context -->
## Context

While [account-scoped-registry-admission.md](account-scoped-registry-admission.md)
reduced manual per-repository onboarding inside enrolled organizations, the
protected Validator registry (`config/direct-pr-registry.json`, 356+ entries)
still suffered five compounding autonomy blockers in production:

1. **Mechanical edits to a monolithic JSON map**: Required checks, scheduled-scan
   flags, and account/override rules were maintained manually across hundreds of
   repository blocks instead of being derived declaratively from repository CI
   workflows and OneDev verification contracts.
2. **Opaque `scheduled_scan: false` opt-outs**: 154 of 356 entries disabled
   scheduled scans without separating intentional governance pauses from
   accidental opt-outs, causing scheduled reconcile sweeps to reject healthy
   repositories (`local_reconcile_profile_not_admitted`).
3. **Stale check-field drift during CI transitions**: When a repository moved
   between OneDev-hybrid (`onedev/local-verify`) and hosted GitHub Actions
   workflows, verbatim copying of `superseded_checks`, `review_gated_checks`,
   and `published_merge_status_producer` violated strict registry invariants
   on full-workspace compilation.
4. **Single-source wakeup and publication contention**: Reconcile wakeups reacted
   only to OneDev events (leaving GitHub-Actions-only PRs waiting for periodic
   sweeps), `PUBLICATION_REPOSITORY_BUSY` lacked deterministic requeue routing,
   and concurrent PRs modifying shared `project/TICKETS.md` indices hit merge
   conflicts (`merge_state_status=DIRTY`).
5. **No incremental cache boundary**: Re-evaluating hundreds of repositories on
   every CI update without a SHA-256 fingerprint cache delayed feedback, even
   though cache hits must remain advisory and never bypass protected digest
   verification.

<!-- docs:section evidence -->
## Evidence

- `subactor/validator-agent#992` introduced `direct-pr-registry.rules.dsl`, the
  compiler/reconciler (`registry_dsl.py`), and the SHA-256 fingerprint cache /
  `refresh-repo` CLI (`registry_cache.py`).
- `subactor/validator-agent#993` regenerated `config/direct-pr-registry.json`
  (`1.3.217` -> `1.3.218`, digest
  `cd46c260fd5a130272487a06c80ca3b72fbabfaa102d9299e5a3accdfa221d43`), enabled
  enrolled `lockerless` / `personauth` / `twinerd` accounts while keeping
  deliberate pauses (`scheduled_scan: false`), and added
  `scripts/refresh-direct-pr-registry.sh`.
- `subactor/validator-agent#994` added deterministic cross-field check
  reconciliation in `_preserve_optional`, verified across 801 inspected
  workspace checkouts (658 compiled policies, cold miss to warm hit in
  `.subactor/cache/direct-pr-registry` passing strict `DirectPrRegistry.load`).

<!-- docs:section alternatives -->
## Alternatives

1. **Continue editing monolithic static JSON by hand**: Rejected because
   fleet growth causes chronic drift, opaque `scheduled_scan: false` opt-outs,
   and serialization bottlenecks across unrelated repository updates.
2. **Allow local unverified workspace caches to override protected policy**:
   Rejected because local workspace state is mutable and candidate-reachable;
   the cache accelerates compilation only and never grants merge authority or
   replaces the pinned protected registry digest.
3. **Adopt a declarative Rules DSL + SHA-256 advisory cache + CI-triggered
   `refresh-repo` hook + strict check reconciliation (adopted)**: Keeps closed,
   digest-pinned protection at merge time while eliminating mechanical fleet
   maintenance and stale policy drift.

<!-- docs:section decision -->
## Decision

Adopt the following normative architecture across `wellmanifest/merge` and
downstream governed ecosystems (`wellmanifest/new-project`,
`wellmanifest/autonomy`, `wellmanifest/nohardcode`, `wellmanifest/wellman`, and
`subactor/validator-agent`):

1. **Declarative Rules DSL as authoring SSOT**: Protected fleet registries MUST
   derive repository policies from a declarative Rules DSL (`*.rules.dsl`) plus
   real inspected project CI workflows and OneDev verification contracts, rather
   than mechanical manual maintenance of static JSON maps.
2. **Advised SHA-256 fingerprint caching**: Compilers MAY cache compiled output in
   an ignored checkout-local `.subactor/cache/` directory keyed by the SHA-256
   fingerprint of DSL rules, base overrides, and inspected CI digests. The cache
   is strictly advisory: runtime publication continues to enforce the exact
   protected registry digest (`--check` fails closed on drift, emitting
   `REGISTRY_DRIFT_DETECTED`).
3. **Post-CI-generation `refresh-repo` hook**: Whenever project workflows or
   OneDev profiles are generated or updated, the toolchain SHOULD invoke an
   incremental `refresh-repo` check for that repository so policy drift is
   surfaced immediately and reconciled through an independent PR.
4. **Deterministic check-field reconciliation**: When compiling or overriding a
   repository entry, preserved fields MUST remain invariant-safe against the
   derived `required_checks`:
   - `superseded_checks` MUST stay strictly disjoint from `required_checks`;
     when `onedev/local-verify` is required, superseded checks move out of
     `required_checks` and into `superseded_checks` only while omitted from
     `required_checks`.
   - `review_gated_checks` MUST stay a subset of
     `APPROVAL_TRIGGERED_CHECKS ∩ required_checks`.
   - `published_merge_status_producer` MUST only be emitted when
     `onedev/local-verify` remains in `required_checks`.
5. **Explicit `scheduled_scan: false` pause auditing**: Account and override
   rules (`respect_repository_scan`) MUST keep intentional `scheduled_scan: false`
   pauses explicitly justified and distinct from default account enrollment.
6. **Serialized `PUBLICATION_REPOSITORY_BUSY` retry, dual-source wakeup, and
   conflict-free ticket ledgers**: Reconcile schedulers MUST treat
   `PUBLICATION_REPOSITORY_BUSY` as a bounded serialization retry rather than a
   terminal test failure, wake up on both OneDev receipts and GitHub Actions
   check completions, and avoid cross-PR merge conflicts on shared
   `project/TICKETS.md` index edits.

<!-- docs:section consequences -->
## Consequences

- Adding, removing, or migrating CI workflows cleanly recomputes the
  repository's required checks without leaving invalid `superseded_checks`,
  `review_gated_checks`, or `published_merge_status_producer` combinations.
- Incremental `refresh-repo` runs keep registry drift visible at CI generation
  time instead of stalling green PRs days later during scheduled sweeps.
- Closed event routing gains explicit `REGISTRY_DRIFT_DETECTED` (priority `90`)
  and `PUBLICATION_REPOSITORY_BUSY` (priority `38`) transitions in
  [`standard/merge-events.env`](../../standard/merge-events.env).
- Deployed Validator runtimes must be promoted to matching `main` releases so
  running sweeps consume the updated rules and reconciler logic without silent
  pin drift.

<!-- docs:section validation -->
## Validation

Verified against live workspace compilation across 801 checkouts (658 compiled
entries) in `subactor/validator-agent#994` (`4f4402e8`) and validated in this
repository via `python3 standard/conformance.py`,
`python3 standard/cqrs_conformance.py`, `./project/governance-check.sh`, and
`wellman check`.
