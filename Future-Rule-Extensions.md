# Future Rule Extensions in RewordApp

RewordApp began as a practical tool for rewriting text using a curated set of built‑in rules. As the project grows, users increasingly expect deeper control, custom logic, and the ability to shape the rewrite process to fit their own workflows. The next major evolution of RewordApp focuses on **Future Rule Extensions**—a shift from a fixed rule set to a flexible, extensible, rule‑driven architecture.

---

## Purpose

- Users can create **custom rules** with their own rewrite algorithms.  
- Users can **override built‑in rules** to change or replace default behavior.  
- RewordApp acts as a **skeleton rewriting engine**, orchestrating the process but not dictating transformations.  
- Communication between the engine and user‑defined logic happens through a **text‑based rule protocol**.

---

## Proposed User‑Defined Rule Format

A user‑defined rule is expressed in a structured, text‑based format:

```
<rule-name>:
  <type>: token | position
  <detect>: pattern | optional
  <priority>: k-th
  <perform>:
    <module>: module-name
    <function>: function-name
    <kwargs>:
      <case>: unchanged | rewrite | mask
      <key-1>: value-1
      ...
      <key-k>: value-k
```

### Meaning of Each Field

- **`<rule-name>`** — The unique name of the user‑defined rule.  
- **`<type>`** — Determines whether the rule applies to a *token* (a group of non‑whitespace characters) or a *position* (a group of tokens based on positional boundaries).  
- **`<detect>`** — An optional pre‑check used to determine whether the token or token‑group qualifies for this rule.  
- **`<priority>`** — Defines the precedence order for conflict resolution. Built‑in rules use the lowest priority (e.g., `999`).  
- **`<perform>`** — Describes how the engine should call the user’s algorithm:
  - **`<module>`** — The module containing the user’s rewrite function.  
  - **`<function>`** — The function to execute.  
  - **`<kwargs>`** — Parameters passed to the function, including:
    - **`<case>`** — Indicates whether the rule should leave text unchanged, rewrite it, or mask it.  
    - Additional key–value pairs for algorithm‑specific configuration.

### Execution Semantics

- The user’s algorithm must return a pair: **`(status, output)`**.  
- If **`status` is `False`**, the engine skips to the next lower-priority rule for the current token or position.  
- If **`status` is `True`**, the engine accepts the output and continues with the next token or position, starting again from the highest‑priority rule.

---

## Proposed Overwrite Rule Format

All overwrite rules must appear under the `overwrite` node:

```
overwrite:
  <builtin-rule>:
    <perform>:
      <module>: module-name
      <function>: function-name
      <kwargs>:
        <case>: unchanged | rewrite | mask
        <key-1>: value-1
        ...
        <key-k>: value-k
```

### Meaning of Each Field
- **`<builtin-rule>`** — The name of the built‑in rules (for example: `rewrite_url`, `rewrite_mac`, `rewrite_ipv4`, etc.).
- **`<perform>`** — Defines how the engine invokes the user’s overwrite algorithm.
  - **`<module>`** — The module that contains the user’s function.
  - **`<function>`** — The function to execute for this overwrite rule.
  - **`<kwargs>`** — Arguments passed to the function.
    - **`<case>`** — Specifies whether the overwrite should leave text unchanged, rewrite it, or mask it.
    - Additional key–value pairs configure algorithm‑specific behavior.

### Execution Semantics

- Overwrite rules run **after** a token or token‑group has been successfully rewritten.  
- Once a rewrite succeeds, the token becomes eligible for overwrite, and the engine passes the raw data to the user’s overwrite function.  
- The user’s algorithm must return the final output, which the engine will **add to or append to** the rewrite result.

---

## Benefits of a Rule‑Driven Architecture

RewordApp gains significant flexibility and long‑term stability by shifting from fixed built‑in rules to a fully rule‑driven model. Several advantages emerge from this design:

- **Custom rewrite behavior becomes first‑class** — Users can define rewrite logic that matches their domain, workflow, or compliance requirements. This makes RewordApp adaptable to technical, editorial, security, or research‑oriented use cases.

- **Built‑in rules become optional, not authoritative** — User‑defined rules override built‑in ones deterministically. This ensures the rewrite output always reflects the user’s intent, eliminating conflicts between default behavior and specialized needs.

- **Clear separation between engine and logic** — The rewrite engine focuses on orchestration, safety, and consistency, while all transformation logic lives in rule files. This separation reduces coupling and makes the system easier to maintain and extend.

- **Portable, human‑readable rule definitions** — The text‑based rule protocol allows rule sets to be version‑controlled, reviewed, audited, and shared across teams. Rules become part of the user’s configuration rather than part of the application code.

- **Extensibility without modifying the core** — New rewrite strategies, detection patterns, or post‑processing steps can be added simply by writing new rules. This encourages experimentation and community contributions.

- **Predictable execution flow** — Priority‑based rule resolution and explicit success/failure semantics make the rewrite pipeline transparent. Users can reason about how rules interact and why a particular transformation occurred.

- **Support for multi‑stage transformations** — Overwrite rules enable post‑processing, enrichment, or layered rewriting, allowing complex pipelines to be expressed cleanly without modifying the engine.

---

## Considerations When Designing or Using Rule Extensions

A rule‑driven system introduces new capabilities but also requires thoughtful design to avoid unintended interactions or performance issues.

- **Rule interactions may become complex** — Overlapping detection patterns or conflicting priorities can lead to ambiguous behavior. Consistent naming, clear priority ranges, and well‑scoped rules help maintain clarity.

- **Performance depends on rule design** — Highly granular rules or expensive user algorithms may slow down processing. Users should balance flexibility with efficiency, especially in large documents or high‑volume environments.

- **Debugging custom logic requires visibility** — Since user algorithms run outside the engine, debugging depends on clear logs, trace output, and introspection tools. Good observability becomes essential.

- **Security boundaries must be respected** — Executing user‑provided modules introduces risk. Environments that load untrusted rules may require sandboxing, validation, or restricted execution policies.

- **Protocol evolution may require migration** — As the rule protocol evolves, older rule files may need updates. Maintaining backward compatibility or providing migration tools can ease transitions.

- **Team governance becomes important** — Shared rule sets benefit from conventions around naming, priority ranges, and rule categories to prevent fragmentation or conflicting behaviors.

- **Overwrite semantics require careful use** — Overwrite rules run after successful rewrites, which means users must understand the difference between primary rewrite logic and post‑processing. Misuse can lead to duplicated or inconsistent output.

