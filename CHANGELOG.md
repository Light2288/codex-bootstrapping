# Changelog

## Unreleased

- Move provider and managed full-model defaults to Sol 6.2 (`gpt-6.2-sol`).
  Keep Luna routing and custom overrides; existing installations adopt the
  new assignments through the backed-up models-only update.

- Distribute delivery-scope guidance that separates release direction from the
  next coherent working increment, preserves autonomous execution inside its
  approved boundary, and stops after verification, review, and reporting.
  Preserve existing approvals; document project-start prompts and later rollout.

- Give new specification/plan pairs the same basename and stable specification
  creation date, with document-specific Created/Updated metadata. Preserve
  historical filenames and lookup, support later-chat resumption by slug or
  path, and distribute the convention through managed guidance.
- Distribute mandatory specification and implementation-plan approvals, Git
  workflow, and interactive clarification as managed guidance defaults.
  Preserve outside copies for manual consolidation and remove all managed
  rules on profile uninstall.
- Add deterministic full/light implementation model routing and the thin
  `$implement-lite` entry point while preserving the configurable full-role
  quality review gate (Sol by default).
- Add mutually exclusive credential-only and models-only provider
  reconfiguration. Model updates are ownership-bounded, backed up, atomic, and
  recoverable after stale-owner or journal-write termination through a stable
  lock and atomically replaced checksummed journal; credential rotation remains
  hidden and Keychain-only.

All notable changes to this project are documented in this file.

## 1.0.0 - 2026-09-23

- Published the `personal` marketplace and `personal-workflows` plugin.
- Added thirteen workflow skills, five managed Codex agent profiles, and the
  safe profile installer.
- Added the provider-neutral macOS bootstrap and no-user-state repository
  verifier.
- Added the optional, secret-safe custom-provider wizard with Keychain and
  environment-variable storage modes.
- Added the safe profile-uninstall helper for managed guidance and agents.
- Added public project, security, contribution, and workflow documentation.
