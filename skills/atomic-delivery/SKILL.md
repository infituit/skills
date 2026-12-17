---
name: atomic-delivery
description: Use when planning or implementing a feature, bugfix, or refactor that will be delivered as commits or PRs; when scope grows during implementation; or before committing or opening a PR. Applies even to small diffs and changes in one module, especially when independent fixes, optimizations, cleanup, or WIP commits accumulate. Not for database atomicity, deployment transactions, or Git command tutorials.
---

# Atomic Delivery

## Core Rule

Deliver one cohesive purpose at a time. A commit is a minimal complete logical change; a PR is a coherent reviewer decision. Correct changes do not automatically belong together merely because they address the same incident, touch the same module, or passed tests.

Define boundaries before implementation, revisit them when scope grows, and check the actual diff before delivery. Do not wait for the user to complain about a large PR.

## 1. Establish the Delivery Unit

Read the request, repository rules, analogous implementations, callers, and any existing diff. Confirm the base and ownership before organizing existing changes; do not assign intent from filenames alone.

Name the observable outcome in one concrete sentence. "Improve workflows" is not a sufficient boundary. Classify proposed work:

| Class                   | Decision                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| Core behavior           | Include the change that delivers the stated outcome.                                              |
| Necessary support       | Keep in the delivery chain; choose the same PR or a preceding prerequisite PR by review boundary. |
| Independent improvement | Defer or deliver separately; do not implement it on the current path just because it is nearby.   |

Use the removal test to identify necessity, not PR placement: if removing an item still leaves the requested outcome correct and complete, it is a candidate for independent delivery. A necessary item can still be a prerequisite PR; do not remove security, error handling, compatibility, or other required safeguards from the delivery chain.

## 2. Preserve Cohesion, Not Smallness

Ask whether a reviewer could reasonably accept A but reject B, or whether reverting A should preserve B. Distinct answers usually indicate distinct review purposes. Also consider separately reviewable prerequisites: B depending on A does not require them to share a PR.

Preserve the required end-to-end path across the delivery chain: a behavior and its necessary callers, authorization, conversions, persistence changes, generated artifacts, corresponding docs, and verification. Necessary support need not share the core PR. Choose boundaries by review purpose, contract, risk, and verification, not by file, technical layer, line count, or an arbitrary PR quota. Do not expose incomplete behavior, such as an API missing required authorization or tenant filtering.

A prerequisite can land first when it has a clear reviewable contract, its own verification, preserves existing behavior on its declared base, and serves an identified consumer in the plan. It need not already have a production caller or deliver the final user-facing outcome alone. Distinguish a concrete prerequisite from speculative unused scaffolding; do not invent abstractions just to manufacture smaller PRs.

Record the dependency graph and merge prerequisites before consumers. Use stacked PRs through the project's established workflow (such as ghstack), or merge the prerequisite before submitting the core PR; independent work stays parallel. Verify each PR against its declared base and the final end-to-end behavior. Roll back consumers before removing required prerequisites, unless another verified plan preserves them. When no safe, separately verifiable boundary exists, keep the changes in one PR.

A PR may contain several commits that jointly express one coherent decision. Separate commits alone do not cure a PR that still bundles independent purposes.

## 3. Recheck Scope During Implementation

When discovering another bug, optimization, or cleanup, rerun the boundary check before adding it. Continue the approved core path; record independent work as deferred. Approval of several ideas is not approval to combine them.

If discovery makes an item necessary, explain the concrete failure without it and update the unit and verification. If that adjustment crosses an authorization, contract, security, or architecture boundary, ask before the affected work; do not silently weaken correctness to keep the diff small.

## 4. Verify and Organize Before Delivery

Inspect the actual diff and staged content, not only the plan. Every hunk must support the unit's purpose. Validate each resulting commit against its parent and each PR against its declared base using relevant checks; report failures, not-run checks, and evidence limits honestly.

Group same-purpose WIP, typo, and fixup changes into complete logical commits when authorized. Do not squash unrelated purposes into a polished-looking giant commit. This skill does not grant permission to rewrite shared history, move another session's work, push, or create PRs; use the repository's execution workflow and existing approvals.

## Delivery Contract

For each proposed unit, state briefly:

- **Purpose:** observable outcome, not a broad module label.
- **Includes / excludes:** necessary support versus independent work.
- **Dependency:** declared base, real prerequisites, and merge order, or none.
- **Verification:** what proves this unit, and the actual result when executed.
- **Rollback:** behavior undone and effects on dependent units.

For a small cohesive change, use a few lines, not a mandatory planning document. Ask only for unresolved choices that materially change the boundary.

## Example and Traps

A monitor's oversized all-ID query needs bounded reads and per-page processing. A DAO pagination contract with strict cursor errors can be reviewed and verified in prerequisite PR A, followed by monitor integration in PR B based on A. PR A alone does not resolve the incident; PR B may claim resolution only after verifying the complete path on top of A. If no meaningful safe DAO boundary exists, keep both together. An independent result-write fix or fairness policy stays separate, not stacked without a real dependency.

- "All tests pass" proves neither cohesion nor permission to combine work.
- "Same incident/module" does not establish a dependency.
- "Necessary means same PR" confuses dependency order with review boundaries.
- "One commit means atomic" confuses count with purpose.
- "Smaller is better" does not justify a broken or unsafe slice.

## Companion Boundaries

Use `minimal-correct-change` for implementation scope and owning-layer decisions. When explicitly asked to diagnose or split an existing oversized PR, use `reviewer-friendly-pr-split`; use the applicable PR-creation or restructuring workflow for execution. Do not change their triggers or replace their permissions with this skill.

## References and Checks

The [atomic-commit article](https://sspai.com/post/95404) motivates separating distinct tasks and consolidating same-purpose fragments. This skill defines delivery judgment, not a Git command recipe or blanket history-rewrite policy.

Use `evals/evals.json` for mixed-purpose pressure, complete cross-layer delivery, prerequisite stacks, and mid-implementation scope/ownership checks. Test trigger selection separately before claiming automatic invocation is reliable.
