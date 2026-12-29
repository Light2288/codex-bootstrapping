# Sol 6.2 Migration Specification

**Slug:** `sol-6-2-migration`
**Type:** chore
**Status:** APPROVED
**Created:** 2026-12-29
**Updated:** 2026-12-29
**Provenance:** User request to migrate everything using Sol 6.1; selection of repository and active setup; "design confirmed"; separately presented DRAFT specification approved by "Please implement the plan."
**Approval evidence:** "design confirmed" approved Stage 1 scope/design only. The DRAFT specification was then presented in chat; the subsequent "Please implement the plan." approves that pending specification only. No separate implementation plan had yet been presented, so implementation is not authorized until that plan receives its own explicit approval.

This specification was first drafted unsaved in Plan mode on 2026-12-29 and
saved after specification approval in Default mode on the same date. Initial
artifact resolution found no existing specification or plan for this migration.

## Problem and desired outcome

The repository and active Codex setup currently select `gpt-6.1-sol` for the
default model and full-model work. Move these assignments to `gpt-6.2-sol`
(Sol 6.2), including shipped defaults, installed workflow guidance, and managed
agents.

This is one focused increment. Coordinating repository and local changes
produces a verifiable outcome because the existing installer intentionally
preserves configured model assignments.

## Design and constraints

Use the existing configuration, routing, installation, and recovery mechanisms.

- Update provider defaults, the integration map, managed guidance, full-model
  agent templates, workflow instructions, tests, fixtures, current
  documentation, and changelog.
- Migrate the active top-level model, managed `full` assignment, and
  `doc-analyst`, `document-worker`, `review-audit`, and `review-quality` profiles
  through the existing backed-up transactional updater.
- Refresh installed workflow content through the supported plugin
  installation process.
- Preserve `gpt-6-luna`, reasoning settings, provider settings, credentials,
  unrelated content, and supported custom model override behavior.
- Preserve historical specifications, plans, and execution evidence. Old
  identifiers may remain in clearly identified historical records, recovery
  backups, or explicit migration test inputs.
- Do not edit installed caches manually, modify upstream Superpowers,
  introduce abstractions, or redesign the installer.

## Acceptance criteria

- **AC-01 — Shipped defaults:** Provider configuration defaults and packaged
  full-model routing consistently use `gpt-6.2-sol`.
- **AC-02 — Agent assignments:** The four packaged full-model agents use Sol
  6.2. `review-spec` continues using `gpt-6-luna`.
- **AC-03 — Instruction consistency:** Current workflow instructions,
  examples, documentation, and default-model test expectations agree on Sol
  6.2.
- **AC-04 — Active setup:** The active top-level model, managed `full`
  assignment, and four full-model agent profiles use `gpt-6.2-sol`.
- **AC-05 — Installed workflows:** Supported installation refreshes the
  relevant installed workflow content; inspection confirms its full-model
  default references use Sol 6.2.
- **AC-06 — Preservation and recovery:** Local migration retains existing
  validation, backups, ownership boundaries, rollback, and
  interrupted-transaction recovery. Unrelated configuration and content remain
  unchanged.
- **AC-07 — Lifecycle compatibility:** Fresh installation selects the new
  defaults; supported overrides survive reinstall; the migrated profile passes
  consistency and idempotence checks.
- **AC-08 — Verification:** Repository verification passes. Remaining Sol 6.1
  references in the relevant repository and active installation are reviewed
  and explained.
- **AC-09 — Delivery:** Complete the required review and local commits on an
  implementation branch after separate specification and plan approvals. Do
  not push or merge.

## Verification and limitations

Use the repository verifier and existing temporary-home tests to check provider
defaults, routing, installation, override preservation, and migration from old
assignments. Inspect the active setup and installed workflow content after
rollout.

Configuration checks establish consistent model selection; they do not prove
provider inference succeeds. Report any unobserved runtime behavior explicitly.
Updated assignments require a new Codex task; this conversation's loaded
configuration remains unchanged.

**Execution endpoint:** Complete the repository and active-setup migration,
verification, review, and local commits; report evidence and limitations, then
stop before further work.

## Approval state

Stage 2 was approved by "Please implement the plan." The separate implementation
plan was subsequently presented, saved, and approved by "approved". Both
artifacts are saved; Stage 4 implementation of the approved scope is authorized.

## Completion

The approved migration is complete in the repository and active setup.
Repository verification passed (160 tests), all 42 installed plugin files
matched repository content, and the sequential specification/quality review
passed without findings. Six backups preserve original routing targets; Luna,
unrelated configuration, permissions, and Superpowers content were preserved.
Evidence and reviewer identities are recorded in the paired implementation
plan. Provider inference remains unobserved. The implementation branch is
retained locally without pushing or merging.
