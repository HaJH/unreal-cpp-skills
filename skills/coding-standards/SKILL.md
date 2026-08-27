---
name: coding-standards
description: >
  C++ and Unreal Engine coding standards reference. Use when writing, modifying,
  or reviewing C++ code in UE projects. Covers naming conventions, formatting,
  class design, functions, resource management, error handling, const/expressions,
  performance, concurrency, and UE-specific patterns.
  Use /unreal-cpp:coding-standards <topic> to look up a specific topic.
---

# C++ / UE Coding Standards

Universal coding standards for Unreal Engine C++ projects. Project-specific rules are separate.

## Usage

`/unreal-cpp:coding-standards <topic>` — look up a specific topic.
`/unreal-cpp:coding-standards` — show available topics.

## Topics

If `$ARGUMENTS` is empty, display this topic list and stop:

```
== C++ Core ==
  class-design   - struct vs class, Rule of Five, explicit, virtual dtor, member init
  functions      - Parameter passing, return values, function size
  const          - const correctness, constexpr
  expressions    - Initialization, nullptr, narrowing, range-for, no goto
  resource       - RAII, smart pointers, no new/delete
  performance    - Profiling first, data locality, algorithm > micro-opt
  concurrency    - Atomics, locks, tasks, ParallelFor, no busy-wait

== UE Standards ==
  naming         - Type prefixes (A/U/F/I/E/T/S/b), PascalCase, verb functions
  format         - Allman braces, tabs, #pragma once, single-line vars
  error          - check/ensure/verify (no exceptions)
  ue-types       - Containers, strings, delegates, blueprints, assets, logging, timers
```

## Execution

When `$ARGUMENTS` is provided:

### 1. Normalize topic

Map aliases: `name`/`naming-convention`→`naming`, `brace`/`style`→`format`, `check`/`ensure`→`error`, `raii`→`resource`, `string`/`container`/`delegate`/`blueprint`/`asset`/`log`/`logging`/`timer`→`ue-types`, `perf`→`performance`, `class`/`struct`→`class-design`, `func`→`functions`

### 2. Load reference

Read the matching reference file:

| Topics | File |
|--------|------|
| class-design, functions, const, expressions, resource, performance, concurrency | [references/cpp-core.md](references/cpp-core.md) |
| naming, format, error, ue-types | [references/ue-standards.md](references/ue-standards.md) |

### 3. Output format

```
## <Topic> — Coding Standards

### Rules
- [Extracted rules from reference file relevant to this topic]

### Examples
[Code examples from reference]

### Checklist
- [Quick verification items for this topic]
```
