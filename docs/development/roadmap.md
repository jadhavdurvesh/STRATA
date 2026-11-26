# STRATA Development Roadmap

STRATA is in its foundation stage. Roadmap items are planned, not claims of implemented functionality.

## Milestone 0 — Foundation

- [x] Create the public repository.
- [x] Establish product README and initial architecture direction.
- [ ] Confirm stack and component boundaries.
- [ ] Add contribution and development conventions.
- [ ] Add CI for formatting, linting, and tests.

## Milestone 1 — Repository intelligence

- [ ] Open a local repository safely.
- [ ] Scan files with ignore rules.
- [ ] Detect languages and project manifests.
- [ ] Report scan progress and diagnostics.

## Milestone 2 — Parsing and symbol model

- [ ] Integrate Tree-sitter parsers.
- [ ] Extract modules, classes, functions, and methods.
- [ ] Normalize symbols into shared schemas.
- [ ] Preserve source locations and parser diagnostics.

## Milestone 3 — Dependency graph

- [ ] Resolve imports and module dependencies.
- [ ] Build typed graph nodes and edges.
- [ ] Persist snapshots locally.
- [ ] Add graph query and filtering APIs.

## Milestone 4 — Visualization

- [ ] Build an interactive architecture canvas.
- [ ] Add node selection and relationship inspection.
- [ ] Support filtering, search, and graph navigation.
- [ ] Handle large graphs through aggregation and progressive detail.

## Milestone 5 — Deterministic analysis

- [ ] Detect cycles and dependency hotspots.
- [ ] Calculate initial complexity and coupling metrics.
- [ ] Produce evidence-backed findings.
- [ ] Add change impact traversal.

## Milestone 6 — Intelligence and evolution

- [ ] Add optional AI explanations grounded in findings.
- [ ] Compare architecture snapshots across Git commits.
- [ ] Generate reviewable refactoring proposals.
- [ ] Add opt-in security and dependency analysis.

## Release principle

Do not market a capability as available until it is implemented, tested, and documented. Each milestone should leave the repository in a runnable, reviewable state.
