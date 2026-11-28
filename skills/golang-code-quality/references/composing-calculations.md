# Composing Different Calculations

## Intent

When variants have different starting data and derivation rules but provide the same capability, isolate their algorithms behind one small interface. If callers need both variants, a coordinator can implement that same interface and hold the variants as interface-valued fields.

This is object composition, not anonymous field embedding or simulated inheritance. Three implementations are an example, not a required architecture. Follow the project's existing conventions and obtain approval for a disclosed structural departure before adopting it.

## Recognize the Boundary

Consider a deployment-policy calculation:

- Forward calculation expands scope into desired targets, resolves forward conflicts, and analyzes changes.
- Reverse calculation discovers existing owned objects by spec type and derives removal tasks. It does not start by expanding the forward scope.
- Execution and preview consume the calculation result, including metadata beyond the task list.

Passing a reverse flag through scope expansion, conflict resolution, and analysis can force a different algorithm through assumptions that do not apply. Merely extracting two preparation helpers can retain that coupling if both still feed a forward-only analyzer.

First compare the actual inputs, dependencies, invariants, and outputs. A different final operation alone does not justify splitting the entire algorithm.

## Common Contract, Separate Algorithms

Use the owning package's real types; this is a structural sketch, not a complete implementation:

```go
type policyCalculator interface {
    Calculate(ctx context.Context, policies []Policy) (*Calculation, error)
}

type forwardCalculation struct {
    // Existing scope calculator, conflict resolver, and analyzer dependencies.
}

type absentCalculation struct {
    // Dependencies for discovering owned objects and deriving reverse tasks.
}

type mixedCalculation struct {
    forward policyCalculator
    absent  policyCalculator
}
```

All three implement `policyCalculator`. The handler depends on that contract; construction wires concrete implementations. Keep the interface package-private when no external caller needs it. Introduce neither an additional interface per direction nor a generic registry without a concrete need.

- **Forward implementation:** preserve the complete existing forward algorithm, including ordering and error behavior for forward-only input.
- **Reverse implementation:** own reverse discovery and task derivation. A local `switch` over a finite set of spec types is appropriate; an interface does not require an implementation per case.
- **Mixed implementation:** partition policies, invoke the two calculations, and combine results according to an explicit coordination contract. It owns direction selection, not either algorithm's internals.

Keep required result metadata in the common contract. Returning only tasks is not equivalent when preview also consumes original and resolved candidates. Conversely, do not fill unrelated result fields with invented forward targets just to make reverse calculations fit. If reverse preview requires a different meaning, resolve that contract before claiming support.

## Composition Does Not Define Coordination Semantics

Before wiring the mixed implementation, establish:

| Concern                   | Required decision                                                                                                |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Empty groups              | Skip the implementation or give it an explicit empty-input contract                                              |
| Call order                | Preserve or approve dependency-read order and first-error behavior                                               |
| Failure                   | Define whether any results may escape when either calculation fails                                              |
| Result order              | Preserve the promised ordering; grouping can reorder interleaved input                                           |
| Cross-direction conflicts | Define object identity, ownership, and priority; independent calculations plus append do not resolve competition |
| Cancellation and effects  | Propagate context; keep read-only calculation separate from task execution                                       |
| Preview                   | Preserve metadata semantics, not merely the return type                                                          |

Reuse a resolver only after verifying that its model represents both directions. Do not mandate a shared forward resolver, invent a new priority rule, or label concatenated tasks a complete mixed-convergence algorithm.

For staged delivery, unimplemented reverse branches must return an explicit error, not an empty successful task list. Keep task execution after successful calculation so an unsupported reverse branch cannot cause partial forward execution. A completed composition structure does not establish implemented reverse behavior.

## Why the Interface Pays for Itself Here

There are real alternative implementations and a real consumer of both. A reverse discovery change belongs in the reverse implementation; a routing or coordination change belongs in the mixed implementation. The handler need not acquire either algorithm's dependencies or direction branches.

The costs are additional types, wiring, and a coordination contract. Do not claim speed gains from this separation. Reuse pure helpers and low-level operations where their semantics match, without forcing whole algorithms to share an invalid intermediate representation.

## When Not to Apply

- One short algorithm differs only in its final encoder or action: retain a local `switch` or a small function parameter where appropriate.
- Only one actual implementation exists and no real consumer needs alternatives: use the concrete type or a helper.
- Inputs and outputs differ so much that one interface requires unrelated fields or meaningless methods: reconsider the common capability.
- The existing project contract requires a shared arbitration step: preserve it or seek approval; composition does not waive that constraint.

## Verify

- Forward-only behavior remains equivalent through the extracted implementation.
- Reverse policies do not accidentally run forward scope expansion or forward-only analysis.
- Mixed routing, empty groups, error propagation, ordering, and cancellation match the approved contract.
- Unsupported reverse specs fail explicitly before execution; no fake successful convergence.
- Preview metadata and cross-direction conflict rules are checked independently of compilation.
- Exercise a local-action-only counterexample to ensure the guidance does not force three implementations everywhere.

Case anchor: [bk-nodemgr PR #3865](https://github.com/TencentBlueKing/bk-nodemgr/pull/3865). The case demonstrates the internal composition structure; it is not evidence that reverse task generation or cross-direction conflict handling is complete.
