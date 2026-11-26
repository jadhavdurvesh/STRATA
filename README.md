# STRATA

**Software Topology, Reconstruction & Analysis**

> See the structure behind the software.

STRATA is a local-first software architecture intelligence platform. Its goal is to help engineers understand unfamiliar codebases by reconstructing their structure, visualizing dependencies, identifying architectural risks, and analyzing the impact of changes.

## Project status

**Early development — foundation stage.**

The repository is being established. The capabilities below describe the intended product direction; they are not yet implemented.

## Planned capabilities

- **Architecture graph:** Explore relationships between repositories, packages, modules, files, symbols, and dependencies.
- **Architecture reconstruction:** Infer layers, boundaries, entry points, and communication paths from source code.
- **Technical debt analysis:** Identify complexity, duplication, dead code candidates, and coupling hotspots.
- **Change impact analysis:** Trace downstream dependencies and identify relevant tests before a change.
- **AI engineering assistant:** Explain findings and propose evidence-backed refactoring plans.
- **Architecture evolution:** Compare structural changes across Git commits.
- **Controlled refactoring:** Review proposed changes and diffs before applying them.

## Design principles

1. **Analysis first, AI second.** Deterministic analyzers establish facts; AI explains and helps act on those facts.
2. **Local-first by default.** Source code and analysis data should remain on the user's machine unless the user explicitly enables an external service.
3. **Evidence-backed insights.** Findings should link to concrete files, symbols, locations, and dependency paths.
4. **Human-controlled changes.** No source modifications without explicit review and approval.
5. **Incremental analysis.** Re-analyze only what changed where practical.

## Planned repository structure

```text
STRATA/
├── apps/
│   ├── desktop/              # Desktop application
│   └── visualizer/           # Interactive architecture canvas
├── engine/
│   ├── parser/               # Source parsing and symbol extraction
│   ├── graph/                # Dependency graph construction
│   ├── analyzers/            # Architecture and quality analysis
│   └── intelligence/         # AI orchestration and explanations
├── packages/
│   └── shared/               # Shared types and schemas
├── docs/
│   ├── architecture/         # System design documents
│   └── development/          # Engineering decisions and guides
└── README.md
```

This is the intended layout; directories will be introduced as their components are implemented.

## Initial development priorities

1. Define the system architecture and component contracts.
2. Establish the repository scaffold and development conventions.
3. Build repository scanning and language detection.
4. Implement parsing and symbol extraction.
5. Construct the first dependency graph.
6. Deliver the initial interactive visualization.

## License

No license has been selected yet. Until a license is added, all rights are reserved by default.
