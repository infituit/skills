---
name: golang-code-quality
description: Use before writing or changing Go code, including ordinary feature implementation, refactoring, and review, to consult practical implementation patterns and their applicability. Use even without a reported code smell. Not for Go syntax lessons, formatting-only edits, or library API lookup.
---

# Go Code Quality

## Purpose

A practical Go best-practice reference to consult before everyday implementation. Learn the available approaches, check whether one fits the actual task, and choose the simplest clear implementation. Do not wait for a code smell or review finding.

The references collect concrete implementation techniques, their tradeoffs, and counterexamples. They are options to learn from, not templates to impose. Project rules, domain contracts, and approved local conventions take precedence; this skill does not authorize architectural departures.

## How to Use

1. **Understand the local task.** Inspect the real caller, inputs, outputs, scoped rules, and comparable implementations. Start from the owning layer, not a preferred pattern.
2. **Browse the pattern index below.** Identify whether an approach fits the task's data dependencies or variation. Read the relevant reference before applying it. If none fits, proceed with the straightforward local implementation; no pattern is a valid choice.
3. **Compare with the baseline.** Name the concrete benefit and added cost. Distinguish phases within one algorithm, genuinely different algorithms, and a local action variation. Prefer existing helpers and APIs; do not create interfaces, caches, or frameworks merely to resemble an example.
4. **Preserve the contract.** Check tenant/auth scope, ownership, ordering, cancellation, first errors, partial progress, result meaning, and side effects where relevant. Disclose and obtain approval for changes outside the authorized scope.
5. **Implement and verify.** Keep each unit's responsibility clear, keep errors explicit, and use the narrowest meaningful checks. Measure before making performance claims. Do not expand the task with unrelated cleanup.

## Pattern Index

| Situation                                                                                 | Approach to study                                                            | Applicability boundary                                                                                                   |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| A bounded batch interleaves reusable dependency reads, cache filling, and result assembly | [Phased Dependency Preparation](references/phased-dependency-preparation.md) | Reads can be safely prepared in dependency order; extra memory and changed error/mutation timing are acceptable          |
| Variants have different starting data and derivation rules but expose one capability      | [Composing Different Calculations](references/composing-calculations.md)     | Separate complete algorithms; use a common interface and a same-interface coordinator only when real consumers need them |
| One short algorithm differs only at a final action or encoder                             | Keep a local `switch` or existing function                                   | Do not split the complete algorithm or introduce three implementations for a local difference                            |
| Items form an unbounded stream or later reads depend on earlier writes                    | Preserve incremental, dependency-ordered processing                          | Whole-input preparation can exhaust memory or violate read-after-write behavior                                          |
| The current local implementation already expresses the responsibility clearly             | Keep it                                                                      | Fewer lines, flatter code, or a named pattern alone is not an improvement                                                |

## Shared Judgment

- **Separate responsibilities, not syntax.** A loop is not inherently a problem. Split work when doing so makes a concrete dependency, algorithm, or domain decision easier to change and understand.
- **Reuse semantics, not just shapes.** Matching signatures or similar steps do not establish that two algorithms can share an intermediate model or analyzer.
- **Keep abstraction proportional.** A helper can name a responsibility; an interface can isolate real alternatives; a composed implementation can coordinate them. Stop at the smallest level that meets the task.
- **Account for structure and behavior together.** More phases or types add concepts, storage, and wiring. Grouping can change ordering; prefetch can change partial progress; concatenation does not resolve conflicts.
- **Reason about costs when applicable.** Add consecutive passes rather than multiplying them. Count actual distinct-key dependency calls, auxiliary memory, and underlying I/O separately. Do not force a complexity report onto an unrelated structural change.

## Delivery

Briefly explain the chosen approach and why it fits, or say the existing flow was kept. Mention material tradeoffs, approved semantic changes, and checks performed. Do not produce a full pattern report for an ordinary small implementation.

Use the project's error, conversion, testing, and style guidance where applicable. Consult dedicated Go skills for deeper language or domain topics; this reference does not replace them.

## Evaluation

`evals/evals.json` includes dependency preparation, concrete implementation, composition, counterexamples, and ordinary Go work with no matching pattern. Evaluate whether the agent chooses a suitable approach and preserves the contract, not whether it reproduces a fixed number of loops or types. Compare baseline and with-skill answers, compile concrete code where requested, and keep scenario checks distinct from claims of broad effectiveness.
