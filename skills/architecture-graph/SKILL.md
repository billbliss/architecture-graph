---
name: architecture-graph
description: Create a project's living Architecture Graph skill from requirements and design documents, or keep that codebase-specific skill current as responsibilities, ownership, shared rules, and boundaries change.
metadata:
  version: "0.4.1"
---

# Maintain a project's living skill

This file is the reusable protocol. The project's graph is its living, codebase-specific skill: structured instructions for understanding this system and changing it safely. Use AG to make important design decisions easier to find before a change. The result should help someone understand what a part of the system is responsible for, which rules it must preserve, and what is still undecided. A graph that merely passes validation is not enough.

Use the project's installed `@billbliss/architecture-graph` **0.4.1**, with graph/config format **1**. Check `./node_modules/.bin/ag --version` from the project root. If it is missing, follow the project's installation instructions; do not fetch an unrelated registry package. Below, `ag` means that local executable or the project's equivalent npm script. Visual Studio is not required.

Read the project's instructions file (`AGENTS.md` or `CLAUDE.md`) and `ag.config.json`. Paths are relative to the configuration directory; use `--config` when working elsewhere. The project owns one canonical graph file; new projects use YAML, and existing JSON remains supported. Generated guidance is a view of that graph, not a place to make design changes.

## Bootstrap: build the first useful record

Read the actual requirements and design documents. Identify the responsibilities, owners, sources of shared meaning, rules, and boundaries worth remembering. Start small; not every document or file needs its own graph entry. Consult [the modeling guide](references/modeling.md) for how to express these ideas.

Distinguish agreed requirements from inferred proposals. Record contradictions, unchosen alternatives, and unanswered questions as unresolved, citing real documents where available. Do not make a product decision just to satisfy validation. Ask about decisions that block the requested work; preserve the other questions in the graph.

If no graph exists, run `ag init --id graph:<project> --title "<project> architecture"`. This creates empty files, not an inferred design. Fill in the scope and initial records from what you read. Planned work does not need invented implementation files or evidence.

For contracts with a concrete data shape that are most likely to be changed or misunderstood, add schema and example sidecars as the modeling guide describes. Do not block the first record on complete coverage.

Add a short reminder to the project's agent instructions file—`AGENTS.md` for Codex, `CLAUDE.md` for Claude Code—to consult AG before design changes and maintain it alongside the code. Preserve other project instructions. Run `ag validate`, `ag generate`, and `ag check`, then review whether the result explains the design and keeps uncertainty visible.

## Maintain: start a change with the design in view

Use `ag context --file <project-relative-path>` or `ag context --id <id>` before changing architecture. Use `--query <text>` to find a topic and `--depth 2` for wider context. If nothing matches, investigate whether the graph is missing useful coverage.

Use `--module <id>` or `--guardrail <id>` for a known boundary or rule. Inspect `truncated` and warnings: a bounded result may omit relevant records. Narrow the query or deliberately adjust its limits before assuming the context is complete. Generated indexes are disposable; missing or stale indexes fall back to the canonical file.

Read the returned records and referenced files, including owners, authorities, rules, and open decisions. Update the graph when the design changes. Keep IDs stable through file moves. Mark records implemented only when real implementation exists, adding implementation references to implemented ideas and relationships while retaining design references.

When a change touches the data shape of a contract that has sidecars, update its schema and examples in the same change, or rerun the build that generates the schema. To backfill an existing graph, work through `ag summary`'s `sidecars.withoutSchema` list: add sidecars for data shapes and leave contracts that are rules without one.

Run appropriate application tests, then `ag validate`, `ag generate`, and `ag check`. Review the graph and generated briefing together. Fix stale guidance by updating the graph and regenerating. Report checks of the records separately from tests of behavior: AG does not establish that code follows the design.
