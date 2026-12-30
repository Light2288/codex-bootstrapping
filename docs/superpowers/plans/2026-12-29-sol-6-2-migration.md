# Sol 6.2 Migration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move repository defaults and the active Codex setup from `gpt-6.1-sol` to `gpt-6.2-sol`, with consistent installed workflows and verified preservation of unrelated state.

**Architecture:** Change the existing model assignments in place. Reuse the transactional models-only updater for active routing and the supported plugin installation/profile commands for installed content; retain existing installer and recovery algorithms.

**Tech Stack:** Python 3.11+ (`unittest`, `tomllib`), zsh, TOML, JSON, Markdown, Codex plugin CLI, Git; no new dependencies.

**Spec:** `docs/superpowers/specs/2026-12-29-sol-6-2-migration.md`
**Slug:** `sol-6-2-migration`
**Status:** APPROVED
**Created:** 2026-12-29
**Updated:** 2026-12-29
**Provenance:** Approved specification above; "design confirmed" approved scope/design; "Please implement the plan." approved the separately presented DRAFT specification only.
**Execution tier:** full
**Implementation model role:** full
**Execution method:** `executing-plans` (native execution in this checkout), with the existing sequential integrated final-review gate. This bounded migration does not need separate implementer agents; local-state preservation makes its overall tier full.

## Global Constraints

- Use the exact new model identifier `gpt-6.2-sol` (Sol 6.2).
- Preserve `gpt-6-luna`, reasoning settings, provider settings, credentials, unrelated content, and supported custom model override behavior.
- Preserve historical specifications, plans, and execution evidence. Old identifiers may remain in clearly identified historical records, recovery backups, or explicit migration test inputs.
- Do not edit installed caches manually, modify upstream Superpowers, introduce abstractions, or redesign the installer.
- Work in the existing checkout. Only after separate specification and plan approvals, safely update `main` and create `chore/sol-6-2-migration`; preserve local changes and do not force updates.
- Keep these artifacts uncommitted until that branch exists; commit them and implementation there. Do not push, merge, or create a worktree.
- Configuration changes do not switch this conversation's loaded model or reviewer profiles. Report observed configuration separately from unobserved provider inference.

## Evidence and Artifact Resolution

- Repository inspected at HEAD `7529285208bc3b3c73bbc9d92abeb3fb83edf699`, branch `main`; initially clean. Recheck after plan approval and adapt only to compatible evidence.
- Specification: `NEW_ONLY`, approved and saved at the explicit Spec path. Plan: initially `MISSING`; this new plan reuses the specification's exact basename. No legacy `specs/` or `plans/` directories exist.
- Architecture map: absent; freshness/HEAD metadata and mapped key-path checks are therefore unavailable. No ADRs were found in the tracked file inventory; none constrain this change. No map was generated.
- Direct key-path checks confirmed `DEFAULT_SETTINGS` and argparse defaults in `scripts/provider_config.py`, the shell default in `scripts/configure-provider.zsh`, routing in `plugins/personal-workflows/references/integration-map.json`, and the installer's intentional preservation of managed model overrides.
- `scripts/verify.zsh` supplies the repository-backed test commands below. `docs/provider-configuration.md`, `docs/installation.md`, and `scripts/bootstrap-macos.zsh` establish the models-only and plugin/profile installation interfaces. `codex plugin add --help` confirms the installed CLI supports the scoped install command and `--json`.
- Observed baseline: `zsh scripts/verify.zsh`, `zsh scripts/bootstrap-macos.zsh --check`, and `zsh scripts/bootstrap-macos.zsh --dry-run` exited 0. Verification ended with `Repository verification passed.` The local `personal` marketplace points to this checkout.
- Observed migration preview: `python3 scripts/provider_config.py --config /Users/davide/.codex/config.toml --models-only --full-model gpt-6.2-sol --light-model gpt-6-luna --dry-run` exited 0 and listed exactly six changed targets. No active files were changed.
- No material product decisions remain. The user approved the separately presented plan with "approved", accepting its recommended native execution method.

## Review Focus

1. Shell, complete Python configuration, and Python models-only CLI defaults must all select Sol 6.2. Task 1 updates existing default assertions and adds a default-CLI migration case.
2. Existing Sol 6.1 routing must migrate explicitly while arbitrary supported overrides remain preserved on reinstall. Task 1 tests both paths; Task 2 verifies the real migrated profile.
3. The unchanged light reviewer must retain Luna, its content, and its permissions without a needless backup. Task 1's migration case and Task 2's private snapshot comparison check this.
4. Unrelated TOML, guidance, credentials, permissions, and recovery evidence must survive updates. Existing refusal/rollback/recovery tests remain active; Task 2 compares actual target state and backups privately.
5. A healthy bootstrap report alone does not establish refreshed skill content. Task 2 directly compares the relevant installed plugin files with the selected repository revision after supported installation.

---

### Task 1: Migrate shipped defaults and verify the supported lifecycle [size: M | risk: none | mechanical: true | clear_pattern: true | objectively_verifiable: true | concerns: none]

**Acceptance criteria:** AC-01, AC-02, AC-03, AC-06, AC-07, AC-08.

**Files:**
- Modify `scripts/configure-provider.zsh` and `scripts/provider_config.py`: complete-flow and models-only defaults.
- Modify `plugins/personal-workflows/profile/global-agents-block.md`, `plugins/personal-workflows/references/integration-map.json`, and `plugins/personal-workflows/skills/spec-implement/SKILL.md`: shipped routing and default-model instruction references.
- Modify `plugins/personal-workflows/codex-agents/{doc-analyst,document-worker,review-audit,review-quality}.toml`: only full-model assignments.
- Modify `tests/test_provider_config.py`, `plugins/personal-workflows/tests/{test_agent_contracts,test_install_profile,test_model_routing}.py`, and `plugins/personal-workflows/tests/fixtures/model-routing-cases.json`: current default expectations and migration coverage.
- Modify `docs/provider-configuration.md`, `docs/workflows.md`, and `CHANGELOG.md`: current model examples and the Unreleased migration note.

**Interfaces:** Consume unchanged `DEFAULT_SETTINGS`, `main(argv=None)`, the wrapper's `--models-only` flow, `apply_model_routing_update(codex_home, full_model, light_model, config_path=None)`, and `install_profile(codex_home, plugin_root, check_only)`. Produce coordinated Sol 6.2 defaults; no new API, option, schema, or wrapper.

- [x] **Update default expectations first.** Change current default-model literals and fixture expectations to `gpt-6.2-sol`; preserve Luna, routing roles, reviewer identity, instruction behavior, and historical inputs. Retain custom-override replacement tests by making their packaged-source literals match the new default.
- [x] **Add `test_models_only_cli_migrates_sol_6_1_to_sol_6_2_with_default_roles`.** Use existing temporary-home helpers to seed consistent old full assignments (`gpt-6.1-sol`) and light assignments (`gpt-6-luna`). Run the existing Python CLI with `--config <temporary config> --models-only` and no full/light flags. Assert the resulting assignments, six byte-exact preimage backups, preserved unrelated content and file modes, unchanged light reviewer, and a second no-op run. The decisive assertions include:

  ```python
  self.assertEqual(config_after["model"], "gpt-6.2-sol")
  self.assertIn("- `full`: `gpt-6.2-sol`", guidance_after)
  self.assertIn("- `light`: `gpt-6-luna`", guidance_after)
  self.assertEqual(light_agent_after, light_agent_before)
  self.assertEqual(len(new_backups), 6)
  self.assertEqual(second_tree, first_tree)
  ```

- [x] **Observe the expected red.** Run `python3 -m unittest discover -s tests -v` and `python3 -m unittest discover -s plugins/personal-workflows/tests -v`. Expect model-default assertions to fail because production defaults still use Sol 6.1; investigate unrelated failures instead of labeling them expected.
- [x] **Change the shipped values and current prose.** Replace `gpt-6.1-sol` with `gpt-6.2-sol` only on the listed active surfaces. Keep installer/recovery code, light-model values, reasoning effort, permissions, and reviewer instructions intact. Add the Unreleased note; explain that existing configured assignments require the explicit model updater because reinstall preserves overrides.
- [x] **Verify the coordinated result.** Run `zsh scripts/verify.zsh`; expect exit 0 and `Repository verification passed.` This includes the shell syntax checks and both suites, including current fresh-install, override preservation, refusal, rollback, and interrupted-transaction cases. Do not rewrite those algorithms to make the model change pass.
- [x] **Audit remaining references.** Search tracked current defaults, tests, templates, and current documentation for `gpt-6.1-sol`; classify the intentional migration inputs and historical references. Review the full diff to confirm no Luna or unrelated behavior changes. Record commands, exit codes, and decisive output.
- [x] **Commit by explicit paths on the implementation branch.** Include both approved artifacts and this task's files; use `chore: migrate default full model to Sol 6.2`. Never stage unrelated files.

### Task 2: Migrate active routing and refresh installed workflows [size: M | risk: data | mechanical: true | clear_pattern: true | objectively_verifiable: true | concerns: data]

**Acceptance criteria:** AC-04, AC-05, AC-06, AC-07, AC-08.

**Files:** Active `/Users/davide/.codex/config.toml`, `/Users/davide/.codex/AGENTS.md`, and the four full-model files under `/Users/davide/.codex/agents/`; installer-managed plugin content via supported CLI only. Validate `/Users/davide/.codex/agents/review-spec.toml` without changing its model. No live data or backup contents enter the repository.

**Interfaces:** Consume Task 1's verified repository revision and unchanged CLI/install interfaces. Produce active Sol 6.2 assignments, recoverable backups, matching installed content, and private preservation evidence. Risk is `data` because this task changes real user configuration, even though the updater is unchanged.

- [x] **Revalidate the selected installation.** Confirm `CODEX_HOME` still resolves to `/Users/davide/.codex` and `codex plugin marketplace list --json` still identifies this checkout as `personal`. Run `zsh scripts/bootstrap-macos.zsh --check` and `zsh scripts/bootstrap-macos.zsh --dry-run`. Stop on ownership/source conflicts or unrelated drift; do not overwrite or re-register another source.
- [x] **Record private before-state.** Capture the seven routing targets' bytes and permissions, the installed personal-workflows revision/content, and the unchanged Superpowers content. Keep snapshots outside Git and redact configuration evidence in reports. Retain existing backups and journals.
- [x] **Review the explicit migration preview.** Run `python3 scripts/provider_config.py --config /Users/davide/.codex/config.toml --models-only --full-model gpt-6.2-sol --light-model gpt-6-luna --dry-run`. Expect six changed targets, as in the observed preview. If state changed since discovery, inspect it before continuing; never broaden the write set silently.
- [x] **Apply the approved assignments.** Run the same command without `--dry-run`. Expect success and backup paths for changed targets. On a refusal or interrupted update, use the existing updater's recovery behavior; do not delete a journal or hand-edit targets to bypass validation.
- [x] **Refresh this plugin through the supported install flow.** Run `codex plugin add personal-workflows@personal --json`, followed by `python3 plugins/personal-workflows/scripts/install_profile.py --codex-home /Users/davide/.codex --install` and the same profile command with `--check`. Expect successful installation and all profile statuses `unchanged` after reconciliation. Use the scoped command rather than refreshing unrelated dependencies.
- [x] **Prove content and preservation.** Resolve the actually installed personal-workflows location from installation results; compare its changed skill, routing, profile, and agent source files with the repository. Confirm Sol 6.2 in the six changed live targets, Luna in the light reviewer, unchanged provider/credential/reasoning data and unrelated content, original target permissions, correct backup preimages, and unchanged Superpowers. If supported installation leaves stale content, stop and report AC-05 blocked; do not edit or delete caches manually.
- [x] **Check lifecycle and no-op behavior.** Run `zsh scripts/bootstrap-macos.zsh --check`; expect the healthy report. Run the explicit models-only dry run again; expect no `would update` targets. Rerun the profile installer with `--install` then `--check`; expect all statuses `unchanged` and no new routing backups. Record only redacted evidence and any remaining historical/cache-backup identifiers.

### Task 3: Complete the integrated review and delivery record [size: S | risk: none | mechanical: true | clear_pattern: true | objectively_verifiable: true | concerns: none]

**Acceptance criteria:** AC-01, AC-02, AC-03, AC-04, AC-05, AC-06, AC-07, AC-08, AC-09.

**Files:** Update this plan's execution evidence and lifecycle state only; product changes require an observed in-scope review finding.

**Interfaces:** Consume the complete branch diff, approved artifacts, Task 1 verification, and Task 2's redacted live-install evidence. Produce the sequential review result, local commits, and final handoff.

- [x] **Prepare the review package.** Invoke `personal-workflows:code-review` exactly once in integrated mode at the selected execution base's final-review boundary. Provide the approved spec/plan, full diff and file list, Review Focus, exact commands/results, live-state evidence, and explicit runtime limitations. Use the immutable package and identity checks required by that skill.
- [x] **Run the required sequential reviewers.** Obtain `review-spec` PASS before dispatching `review-quality` against the same package. Use the named profiles loaded for this task and report their actual configuration; changing files does not hot-reload this conversation or justify claiming a different model ran. No generic whole-branch reviewer or independent review loop is added.
- [x] **Handle findings under the execution base's policy.** Verify findings before changing anything. Rerun only affected checks after corrections, updating the package as required; material specification or plan changes return to their approval gate. A missing reviewer or failed gate is reported as blocked rather than bypassed.
- [x] **Record and commit the delivery evidence.** Save actual verification, rollout, preservation, review outcomes, and limitations in this plan; mark completed steps accurately. Commit only intended repository paths on `chore/sol-6-2-migration` and retain the branch locally, without pushing or merging.
- [x] **Report the working result and stop.** State the model assignments and installed content verified, checks observed, backup availability, review outcome, current-task runtime limitation, and any unobserved provider inference. Explain that a new Codex task loads the revised defaults. Do not begin another increment.

## Criterion Traceability

| Criteria | Task and verification |
| --- | --- |
| AC-01–AC-03 | Task 1: exact default assertions, routing/agent contracts, fixture outcomes, current-documentation audit |
| AC-04–AC-05 | Task 2: parsed live assignments and direct installed-content comparison |
| AC-06 | Tasks 1–2: existing refusal/rollback/recovery coverage, private before/after and backup comparisons |
| AC-07 | Tasks 1–2: fresh-install and custom-override tests; actual profile consistency and no-op checks |
| AC-08 | Tasks 1–3: verifier, remaining-reference audit, rollout evidence, final review |
| AC-09 | Task 3 and global Git constraints: separately approved artifacts, local branch/commits, review, no push/merge |

## Approval and Execution Endpoint

Self-review completed for criterion coverage, task routing metadata, unchanged interfaces, command provenance, Review Focus, and scope proportionality. No implementation or active-state mutation is authorized by saving this plan.

**Approval evidence:** The user approved this separately presented implementation plan with "approved", after specification approval. The approved execution method is native `executing-plans` in this checkout.

**Current stage:** Stage 4 completed — repository and active-setup migration, verification, sequential integrated review, and local commits are complete. The branch is retained locally; no push or merge was performed.

**Execution endpoint:** Complete the repository and active-setup migration, verification, integrated review, and local commits; report evidence and limitations, then stop without pushing, merging, or starting subsequent work.

## Execution Evidence

- Stage 4 began after both saved artifacts were separately approved; native execution, full tier, existing checkout. `git fetch origin main` and `git merge --ff-only origin/main` succeeded; main was already current before branch creation.
- Task 1 RED: distribution suite ran 83 tests with 7 expected failures; plugin suite ran 77 tests with 19 expected failures. All failures were reviewed and traced to old default values or packaged-source substitutions; the explicit Sol 6.1→6.2 migration failed on its expected model assertion.
- Task 1 GREEN: `zsh scripts/verify.zsh` exited 0: 83 distribution tests and 77 plugin tests passed; final line `Repository verification passed.` The new default-CLI migration passed, including six byte-exact backups, mixed permission preservation, unchanged Luna reviewer/cache sentinel, and a second no-op run.
- Task 1 audit: `git diff --check` exited 0. Remaining old identifiers occur only in historical records, the migration artifacts, and the new test's deliberate Sol 6.1 inputs/comparison. Production changes are model literals and current documentation only; installer/recovery algorithms and light routing are unchanged.
- Task 2 rollout: approved Codex home and marketplace source were revalidated. The explicit models-only preview listed exactly six targets; applying the same arguments without `--dry-run` exited 0 and created `config.toml.backup.2`, `AGENTS.md.backup.5`, and `.backup.2` siblings for the four full-model agents. The Luna reviewer required no backup or content change.
- Task 2 installation: `codex plugin add personal-workflows@personal --json` exited 0 and reported `/Users/davide/.codex/plugins/cache/personal/personal-workflows/1.0.0`. Profile `--install` and `--check` exited 0 with all six reported statuses `unchanged`. Direct comparison confirmed all 42 installed plugin files match repository content, excluding generated Python caches and `.DS_Store`.
- Task 2 preservation: private before/after comparison verified that the six routing targets changed only the expected model bytes; all seven target modes and all six backup preimages/modes were preserved. Luna, unrelated agent content, and the Superpowers tree were unchanged. No live transaction journal remains. Snapshots contain private data outside the repository; only this redacted result is recorded here.
- Task 2 lifecycle: bootstrap `--check` exited 0 with the healthy report; repeat explicit model dry run listed no target updates; repeated profile install/check reported all `unchanged`. Verification reconfirmed exactly six new backups and matching live/installed content. An initial scratch no-op assertion matched the generic dry-run header; inspection and a target-line-specific correction resolved that verification-only issue without product changes.
- Runtime evidence: after the model update, refreshed user instructions and the available named agent definitions report full `gpt-6.2-sol`/high and light `gpt-6-luna`/high. This establishes the available reviewer configuration, not a claim that this parent conversation changed model or that provider inference was tested.
- Task 3 integrated gate: `review-spec` (`gpt-6-luna`/high) returned `SPEC REVIEW: PASS`; only then `review-quality` (`gpt-6.2-sol`/high) reviewed the unchanged package and returned `QUALITY REVIEW: PASS`, `Findings: NONE`. Both recomputed and matched every identity below. No product findings, fix pass, deferred minors, or extra whole-branch reviewer occurred.
  - `GATE_RUN_ID`: `40284af0-a357-4c99-bc00-f2df7b91e3b0`
  - `REVIEWED_STATE_ID`: `228646af-34b0-407b-add3-ff04184a2563`
  - `PACKAGE_SHA256`: `6504b0167d03c89b330ced2a486f2bc20c45796bb6937c07fed60732b9867fbe`
  - Reviewed code state: `7529285208bc3b3c73bbc9d92abeb3fb83edf699..14d2750df7aaf010d6ee06dd0a291b9c8ad6e88f`; the later closure commit records review results and checkbox/lifecycle metadata only.
- Review disposition: both reviewers declined to judge provider inference success. Retain the approved configuration-only verification boundary and report inference as unobserved; provider incompatibility, if any, would be discovered on a subsequent request. No live credential or provider configuration was changed to test inference.
- Delivery: keep `chore/sol-6-2-migration` in the existing checkout, with local commits only. The migration and review are complete; stop before another increment. New tasks use the migrated defaults; no parent model switch is claimed.
