# Mandarino — Development Roadmap

This roadmap is a planning document, not a claim that the listed work is implemented. Items should move to **Done** only after code and tests demonstrate the result.

## Working rules

- Keep the production/source repository separate from this ChatGPT-focused planning repository unless the owner explicitly asks to change that.
- Inspect existing code and tests before proposing or making implementation changes.
- Make small, reviewable commits with descriptive messages.
- Do not overwrite model checkpoints, datasets, credentials, or user work.
- Never commit API keys, access tokens, passwords, private datasets, or personal information.
- Do not run long or high-load local training jobs without explicit approval and a safe hardware plan.
- Record assumptions as open questions rather than silently turning them into design decisions.

## Phase 0 — Project definition

**Goal:** make the intended system precise enough to implement without confusing design ideas with existing code.

Tasks:
- [ ] Confirm the canonical source repository and its current state.
- [ ] Record the exact meaning of DTM without inventing an expansion for the acronym.
- [ ] Specify the boundaries between Transformer, Dynamic Connections, and DTM.
- [ ] Define the intended runtime environment and supported build configuration.
- [ ] Identify existing datasets, checkpoints, licenses, and provenance before moving or modifying anything.

Exit criteria:
- Architecture decisions are documented.
- Unknowns and owner decisions are clearly marked.
- No existing source files or model artifacts have been changed merely to satisfy this phase.

## Phase 1 — Buildable baseline

**Goal:** establish a reproducible, testable C++ foundation.

Tasks:
- [ ] Inspect the current C++ project and build system.
- [ ] Document compiler, LibTorch, CUDA, and platform requirements based on actual project files.
- [ ] Add or verify a minimal build target.
- [ ] Add a small smoke test for model construction and a forward pass.
- [ ] Ensure CPU/GPU availability is detected and reported accurately.

Exit criteria:
- A clean build can be reproduced from documented steps.
- Smoke tests pass on the supported configuration.
- Missing CUDA support fails clearly or uses an explicitly selected fallback; it is never misreported.

## Phase 2 — Language-model core

**Goal:** make the decoder-only Transformer independently testable.

Tasks:
- [ ] Document tensor shapes and module interfaces.
- [ ] Verify token embedding, positional representation, attention, feed-forward, normalization, and output projection.
- [ ] Add shape, masking, and numerical sanity tests.
- [ ] Add a tiny deterministic overfit test on a synthetic dataset.
- [ ] Record parameter count and memory estimates.

Exit criteria:
- Unit tests cover the core components.
- A tiny training run demonstrates that loss can decrease without requiring a long full-scale run.
- Checkpoint save/load round-trip is tested.

## Phase 3 — Dynamic Connections

**Goal:** define and validate Dynamic Connections as a distinct mechanism.

Tasks:
- [ ] Write a mathematical and interface-level specification before implementation.
- [ ] Define what connections may change, when they change, and what signals control them.
- [ ] Specify computational and memory complexity.
- [ ] Build an isolated prototype and compare it with a fixed-connection baseline.
- [ ] Add tests for determinism, valid connection state, and serialization if applicable.

Exit criteria:
- The mechanism has a precise contract and measurable purpose.
- Its prototype passes tests and has a baseline comparison.
- No unverified behavior is described as complete.

## Phase 4 — DTM associative memory

**Goal:** implement DTM as a separate memory subsystem with explicit contracts.

Tasks:
- [ ] Specify the memory record: Date, Text, Key, Importance, Confidence, Links.
- [ ] Define read, write, update, delete, retrieval, and link semantics.
- [ ] Define how DTM decides to store an item when the Transformer supplies no write signal.
- [ ] Define how a Transformer-proposed write is validated and passed to DTM.
- [ ] Specify hierarchy, capacity management, persistence, and recovery behavior.
- [ ] Build isolated unit tests using small synthetic memories.
- [ ] Measure retrieval quality, false associations, and update stability.

Exit criteria:
- DTM is a real independent subsystem, not a placeholder or a renamed cache.
- Its contracts, tests, and persistence behavior are documented.
- Transformer/DTM integration is not considered complete until both sides pass integration tests.

## Phase 5 — Integration and evaluation

**Goal:** evaluate the combined system rather than relying on a few hand-picked generations.

Tasks:
- [ ] Define a fixed Russian evaluation set with clear data provenance.
- [ ] Track training loss and validation loss separately.
- [ ] Evaluate memory retrieval with known-answer and distractor cases.
- [ ] Compare the Transformer baseline against Dynamic Connections and DTM variants.
- [ ] Track latency, peak memory, throughput, and failure cases.
- [ ] Keep experiment configurations and results reproducible.

Exit criteria:
- Every claimed improvement is supported by repeatable measurements.
- Regressions and known limitations are recorded.
- Checkpoints and datasets remain recoverable.

## Current status

Only the project direction and architecture notes are currently documented in this repository. No implementation phase is marked complete here. Update this section only after inspecting the canonical source repository and its tests.
