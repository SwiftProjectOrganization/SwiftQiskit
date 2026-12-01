# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

SwiftQiskit is a lightweight, educational quantum-computing simulator written in pure Swift,
with a Qiskit-like API. It is experimental (v0.9.3): the API is unstable and correctness is
prioritized over performance.

This package is the simulation library. The learner-facing pieces live in sibling repos that
depend on it: `../SwiftQiskitApp` (a drag-and-drop app plus the `INTRODUCTION.md` book) and
`../SwiftQiskitPlaygrounds` (Xcode playgrounds that continue where the app stops, using
SwiftQiskit as a remote package). The former `Playgrounds.playground`/`PlaygroundDocs/` are
recoverable at the `pre-playground-removal` git tag.

`API.md` at the repo root is the full API reference (every public type and member, with
signatures and gotchas). It is the place for signatures; this file only covers structure and
gotchas. **Keep `API.md` in sync whenever the public API changes.**

Requirements: swift-tools-version 5.9, platforms macOS 27 / iOS 27 (see `Package.swift`).

## Build, Run & Test

From Xcode, prefer the `xcode-tools` MCP tools (`BuildProject`, `RunProject`, `RunAllTests`).

CLI equivalents:

```bash
swift build                       # build everything
swift test                        # run unit tests
swift run SwiftQiskitExamples     # Bell-state CLI demo
```

## Targets

| Target | Path | Purpose |
|---|---|---|
| `SwiftQiskit` | `Sources/SwiftQiskit/` | Core simulation library (UI-free) |
| `SwiftQiskitViews` | `Sources/SwiftQiskitViews/` | SwiftUI views shared by the app and playgrounds |
| `SwiftQiskitExamples` | `Examples/` | CLI Bell-state demo |
| `SwiftQiskitTests` | `Tests/SwiftQiskitTests/` | Core tests |
| `SwiftQiskitViewsTests` | `Tests/SwiftQiskitViewsTests/` | Views tests |

Product and module names match the targets (`import SwiftQiskit`, `import SwiftQiskitViews`).
`SwiftQiskitViews` depends only on `SwiftQiskit`; anything that needs SwiftUI goes there so the
core stays UI-free. There is no GUI target in this package; the app lives in `SwiftQiskitApp`.

## Architecture (bottom-up)

### Math (`Sources/SwiftQiskit/Math/`)

- `Complex.swift`: value-type complex numbers, including polar form (`argument`,
  `init(magnitude:argument:)`, `Complex.exp`, `Complex.pow`).
- `ComplexVector.swift`: arithmetic on raw `[Complex]` as named methods (`adding`, `scaled(by:)`,
  `inner`, `norm`, …) so `Array`'s `+` still concatenates. Never normalizes on its own.
- `Matrix.swift` / `MatrixScalar.swift`: row-major `GenericMatrix<Element: MatrixScalar>`
  (`Complex` and `Double` conform); `Matrix = GenericMatrix<Complex>` is what quantum code uses.
  `adjoint` and `expm(terms:)` exist only on `Matrix`. Declares the `⊗` operator (Kronecker
  `tensor(_:)`). Gotchas: `==` is exact, so use `isUnitary(tolerance:)`; `trace` traps if
  non-square; `permutation(size:image:)` traps unless `image` is a bijection; `expm` adds no
  implicit `-i` (scale by `Complex(0, -theta)` yourself for e^(-iθH)).

### Utils (`Sources/SwiftQiskit/Utils/`)

- `Angles.swift`: `deg2rad`/`rad2deg`. All library angles are radians.
- `String+Padding.swift`: `leftPadding`, used for zero-padded binary measurement keys.

### Gates (`Sources/SwiftQiskit/Gates/`)

Each gate is a caseless `public enum`. Follow these patterns for new gates:

- Fixed gates expose `static let matrix: Matrix`: `HadamardGate`, `PauliX/Y/ZGate`,
  `SGate`/`SDaggerGate`, `TGate`/`TDaggerGate`, `CNOTGate`, `ToffoliGate`, `ControlledZGate`,
  `ControlledYGate`, `SwapGate`.
- Parameterized gates expose `static func matrix(theta:)`: `PhaseGate`, `RX/RY/RZGate`
  (`Rotation.swift`), and `RZZ/RXX/RYYGate` (`TwoQubitRotation.swift`, the `exp(-iθ·P⊗P/2)`
  family).
- Controlled gates also offer a full-register builder `matrix(qubits:…)` for any distinct
  qubits, built as basis-state permutations via `Matrix.permutation`: `CNOTGate`,
  `ToffoliGate`, `ControlledZGate`, `ControlledYGate`, `SwapGate`, and the multi-controlled
  `MultiControlledX/Z/YGate` (`matrix(qubits:controls:target:)`).

### Quantum state (`Sources/SwiftQiskit/Quantum/`)

- `StateVector.swift`: amplitudes; auto-normalizes on init and `apply(_:)`. `measure()`
  **collapses (mutates) the state**. `⊗` puts `self` in the high-order bits.
  `marginalProbabilities(over:)` returns all 2^k keys (including zero-probability ones) in
  the order the qubits were given. `amplitudes` is `internal(set)` for the kernels.
- `StateVector+Kernels.swift`: internal `applyLocal(_:targets:parallel:)`, the in-place
  gather/scatter kernel that applies a gate's small 2ᵏ×2ᵏ tensor to `targets` (skipping zero
  entries, with fast diagonal and 1-qubit paths; parallel via `concurrentPerform` at ≥ 2¹⁴
  amplitudes). Does not renormalize: callers pass unitaries.
- `Dirac.swift`: `Ket` (typealias of `StateVector`), `Bra`, postfix `†`, `Bra * Ket`,
  `Ket * Bra`, `Bra * Matrix`, `StateVector.expectation(_:)`, and basis kets
  (`Ket("01")`, `.zero/.one/.plus/.minus/.plusI/.minusI`).
- `SimulationResult.swift`: shot counts keyed by binary string; `marginalCounts(over:)`
  (observed keys only) and `parityExpectation(qubits:)`.
- `PauliBasis.swift`: `.x/.y/.z` measurement basis (raw values match `pauliRotation` labels).
- `PauliString.swift`: one weighted Pauli term (`[PauliBasis?]`, `nil` = `I`). `expectation`
  is a direct O(2ⁿ) sum (no dense matrix). `isQubitWiseCommuting(with:)` is stricter than
  literal commutativity on purpose: it is what shared-basis measurement needs.
- `Hamiltonian.swift`: an unmerged sum of `PauliString` terms. `commutingGroups()` is a
  greedy QWC partition (Qiskit's default strategy). `trotterCircuit(time:steps:order:)` wraps
  `QuantumCircuit.evolve`.
- `ParameterShift.swift`: `ParameterShift.gradient` (exact when each parameter is a single
  `exp(-iθP/2)` angle) and `GradientDescent.minimize`, a fixed-step optimizer whose `Result`
  includes `history` and the matching `parameterHistory`.
- `StateTomography.swift`: single-qubit Bloch-vector estimation from `measure(shots:basis:)`.
  Returns `(x:, y:, z:)` tuples, not a `BlochVector`, to stay UI-free and avoid colliding with
  `SwiftQiskitViews.BlochVector`. `clampToPhysical` is a rescale, not a real MLE.
- `DensityMatrix.swift`: mixed state ρ; every initializer validates square/2ⁿ/Hermitian/
  trace-1. `partialTrace(keeping:)` keeps qubits in the order given. `blochVector` is nil
  unless 2×2. Eigenvalues use a small file-private Jacobi solver, fine for qubit-count sizes
  only. Internal `applyingLocal`/`applyingKraus` run the gate kernel on ρ as a 2n-qubit
  vector (U on row bits, conj(U) on column bits). `purity`/`expectation` are O(4ⁿ).
- `KrausChannel.swift`: `ρ' = Σᵢ KᵢρKᵢ†`. `isTracePreserving(tolerance:)`,
  `apply(to:)` (whole register) and `apply(to:qubit:)` (2×2 channel on one qubit, via
  `applyingKraus`). Factories: `bitFlip`, `phaseFlip`, `depolarizing`, `amplitudeDamping`,
  `phaseDamping` (pure T2 dephasing).
- `NoiseModel.swift`: optional `singleQubitGate`/`multiQubitGate` channels, each a 2×2
  trace-preserving channel applied to every qubit a gate of that arity touched (`init` traps
  otherwise). `.uniform(_:)` uses one channel for both.

### Circuit (`Sources/SwiftQiskit/Circuit/`)

- `QuantumCircuit.swift`: records operations; **no full matrix is built at record time**.
  Capped at 30 qubits.
  - Each internal `Operation` stores `qubits` (used to place per-gate noise), a short `name`,
    the gate's small `local` tensor in leg order, the register size, and `dense` (set only
    for a caller's full-size `apply(_:)` matrix, which is tagged with every qubit and named
    `"U"`). Built-in gates are recorded via the private `record(actingOn:name:local:dense:)`.
  - Execution runs on `local`: `run()` and `runTrajectories` use `applyLocal`;
    `runDensityMatrix` uses `DensityMatrix.applyingLocal`/`applyingKraus`.
    `Operation.matrix` (the full embedding, built on demand) is only a test reference.
  - Gates: `h/x/y/z/s/sdg/t/tdg`, `p/rx/ry/rz(theta, qubit)` (θ first, as in Qiskit),
    `cx/cy/cz/swap/ccx` and `mcx/mcy/mcz(controls, target)` on any distinct qubits,
    `rzz/rxx/ryy(theta, q0, q1)` on any distinct pair, and `pauliRotation(_:theta:)` (basis
    change + CNOT staircase + one `rz`; matches `Matrix.expm` exactly, including the
    all-`I` global phase).
  - Measurement: `run()`, `runAndMeasure()`, `measure(shots:)`, and
    `measure(shots:basis:)`, which applies `rotateToZ` to a **copy** and leaves the circuit's
    own operations untouched. `measureExpectation(of:shots:)` (for `PauliString` and
    `Hamiltonian`). The `Hamiltonian` overload runs the circuit once and spends `shots` once
    per `commutingGroups()` group rather than once per term.
  - `evolve(_:time:steps:order:)`: Trotterized evolution (`order: 1` Lie–Trotter,
    `order: 2` Strang), one `pauliRotation` per term in `terms` order. It does **not** group
    commuting terms; reorder `terms` first if you want that.
  - `increment`/`decrement(register:controlledBy:)`: ripple-carry ±1 (most-significant
    qubit first) built from `mcx`.
  - Noise: `runDensityMatrix(noise:)` is exact (with `nil` it equals
    `DensityMatrix(run())`); `runTrajectories(noise:shots:)` is the Monte-Carlo unraveling.
  - `operationRecords` is an internal read-only view for `TensorNetwork`.
    `embedSingleQubitGate` (internal free function) is only used by tests (a dense reference for the kernels).
- `TensorNetwork.swift`: a tensor-network view of `operationRecords` (input, gate and
  output nodes, one edge per wire segment; gates ASAP-scheduled into `column`s).
  `contract()` evaluates it with its own gather/scatter code, so agreement with `run()`
  checks the two kernels against each other. Drawn by `SwiftQiskitViews.TensorNetworkView`.

## SwiftQiskitViews (`Sources/SwiftQiskitViews/`)

- `BlochVector.swift`: single-qubit Bloch coordinate from a `StateVector`, a qubit of one
  (`init(_:qubit:)`), a `DensityMatrix` (failable unless 2×2, or `init(_:qubit:)`), or raw
  `x:y:z:`. Exposes `magnitude/theta/phi` and `amplitudes(tolerance:)` (nil unless pure).
- `BlochSphereView`, `BlochProjectionView`, `Bloch3DView`, `BlochExplorerView`: Bloch-sphere
  views (2D oblique, plane projection, rotatable 3D, 3D with θ/φ sliders).
- `CHSHChartView.swift`: minimal stateless `Canvas` line/scatter chart.
- `TensorNetworkView.swift`: stateless `Canvas` drawing of a `TensorNetwork`.
- `ViewExport.swift`: `@MainActor` `View.writePNG(to:scale:background:)` /
  `writePDF(to:background:)` via `ImageRenderer`, plus `ViewExportError`.

## Conventions & Gotchas

- **Qubit indexing:** qubit 0 is the most-significant (leftmost) bit, everywhere.
- **Angles** are radians; parameterized circuit methods take θ first.
- Guard invariants with `precondition(...)`; keep doing this when extending.
- Style: 4-space indent, PascalCase types, camelCase members, no force unwrapping.

## Testing

- `Tests/SwiftQiskitTests/` (one file per feature, e.g. `BellStateTests.swift`,
  `PerformancePathTests.swift`) and `Tests/SwiftQiskitViewsTests/`.
- Tests use the Swift **`Testing`** framework (`import Testing`, `@Test`, `#expect`, struct
  suites), not XCTest.
- **Xcode scheme gotcha:** the schemes are autogenerated (no `.xcscheme`/`.xctestplan` on
  disk). The `SwiftQiskit` scheme's implicit test plan has **no test targets**, so
  `RunAllTests`/`GetTestList` report 0 tests under it. Use the `SwiftQiskit-Package` scheme.
  `swift test` works regardless.
- Measurement tests are statistical (e.g. 40–60% over 1000 shots): expect probabilistic
  assertions, not exact counts.

## Sibling repos

The siblings sit next to this repo under `/Users/rob/Projects/Swift/Qiskit/`. Use them for
reference: `../SwiftQiskitApp` for how the app and the `INTRODUCTION.md` book consume the
library, `../SwiftQiskitPlaygrounds` for the playground pages built on it. Check both before
changing public API, since they depend on it.

## Status & Roadmap

v0.9.3. See `STATUSandTODO.md` for status, what works, the roadmap, and the working TODO list.
