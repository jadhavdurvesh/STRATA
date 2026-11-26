# STRATA System Architecture

## Purpose

STRATA reconstructs and analyzes software architecture from source repositories. It produces a navigable, evidence-backed model of repository structure and relationships.

## High-level pipeline

```text
Repository
  -> Scanner
  -> Language Detection
  -> Language Parsers
  -> Normalized Symbols
  -> Relationship Extraction
  -> Software Knowledge Graph
  -> Deterministic Analyzers
  -> Findings and Visualizations
  -> Optional AI Explanations
```

## Architectural boundaries

### Desktop application

Owns project selection, user workflows, visualization, settings, and explicit approval for source modifications.

### Analysis engine

Owns repository scanning, parsing, symbol normalization, dependency resolution, graph construction, and deterministic analysis. It must be testable independently of the UI.

### Shared contracts

Defines versioned schemas for projects, symbols, graph nodes and edges, diagnostics, analysis runs, and findings.

### Intelligence integration

Consumes structured analysis evidence. It must not silently replace deterministic facts with model-generated guesses. External providers are optional and require user configuration.

## Core domain concepts

- **Project:** A repository or source workspace analyzed by STRATA.
- **Snapshot:** A point-in-time representation of the scanned repository.
- **Symbol:** A module, namespace, class, function, method, or other language construct.
- **Relationship:** A typed connection such as imports, calls, inheritance, implementation, or containment.
- **Graph:** A collection of normalized nodes and relationships for a snapshot.
- **Finding:** An evidence-backed diagnostic produced by an analyzer.
- **Analysis run:** A reproducible execution with tool versions, configuration, and timestamps.

## Initial engineering constraints

1. Preserve source locations for every extracted symbol and relationship where available.
2. Distinguish confirmed relationships from inferred relationships.
3. Support incremental analysis after the initial full scan.
4. Keep repository content local by default.
5. Never modify source files without explicit user approval.
6. Make analyzers deterministic and independently testable.
7. Treat unsupported syntax and parse failures as visible diagnostics, not silent omissions.

## Initial scope

The first milestone focuses on local repository scanning, language detection, symbol extraction, import/dependency relationships, and an interactive graph. AI, historical comparisons, security analysis, and automated refactoring follow after the core model is reliable.
