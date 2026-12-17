# Code quality and AI standards

**Purpose:** not fancy, not 100% optimized, but easy to read, understand, navigate and extend.

Sections 1–3 are written as checkable rules, so a review pipeline can enforce them (see 4.4).

## 1. Principles

- **Least surprise.** Code works as the reader expects. A change that quietly alters behavior is flagged.
- **DRY.** One implementation. Delete the old one when adding a better one. Reuse existing logic instead of re-implementing it elsewhere.
- **KISS: "Is this necessary?"** No parallelism, sorting, ordering, config changes or DTO properties without a need. Prefer readability over precision when precision isn't required. If a fix doesn't really fix the issue, ask how big the issue is.
- **Single responsibility.** Short, focused methods. Split fetch/insert/combine.
- **Separation of concerns.** Business logic, UI and database access are separate. Fetch data at the top level and pass it down.
- **High cohesion, low coupling.** Helpers live where they belong. Avoid co-dependency between modules. Flag changes that break other services. Low coupling is also what makes a component (model, provider) quick to swap.

## 2. Requirements

### Naming

- Descriptive, full words (`transaction_count`, not `n`).
- No single-character names outside lambdas/LINQ.
- Generic domain terms (`location`, not `store`).
- Follow the existing pattern. Rename siblings when a better pattern is introduced.

### Naming syntax

- The language's own casing (C# camelCase locals, Rust/SQL snake_case). Never mixed.

### Spacing and indentation

- Never two blank lines. Blank lines between steps.
- A blank line after the signature for functions longer than ~5 lines.
- Tabs.
- TS semicolons.
- SQL: one clause per line, aligned columns, CTEs instead of nested subqueries.

### Consistency

- Follow the majority of the codebase.
- C#: `var` ~99% of the time.
- Pick one approach (nulls, logging, failure handling) and apply it everywhere. When changing a pattern, update the existing code too.

### Code separation

- Folders by domain/feature (`hooks/`, `components/<feature>/`, `endpoints/<domain>/`).
- Utilities in their own module. Imports at the top.
- Create a type instead of passing loose tuples.

### Strong domain types

- `LocationId`, `AccountId` etc. Convert to primitives only at the logging/DB boundary.
- Counts are `int`/`integer`. `Decimal`/`numeric` only for currency. `bigint` only when really needed.

### No build warnings, ever

### Comments

- Why, not what. Remove comments that restate the code.
- Magic numbers and hardcoded ids become named constants.

### Error handling and failure modes

- Is it critical? Is it recoverable?
- One bad row must not fail the whole job: a failed item becomes `None`, and the failed count is logged.
- No silent defaults that hide bad data (e.g. cost price = 0).
- **A timeout on a call with side effects is an ambiguous outcome.** Retry only if the operation is idempotent.
- **Decide how the system fails under load.** Queues, buffers and memory get explicit bounds, and someone decides what is dropped or rejected when they are full. Unbounded means the machine decides, by crashing.

### Logging

- Readable and traceable.
- Only searchable ids (e.g. `location_id`) as structured fields. Everything else in a readable message.
- Problems get their own warning/error log.
- The same logging across similar jobs.

### Measuring

- **Never trust one number.** Judge changes on speed, delivery/correctness, worst-case latency, memory and errors together.
- Compare under equal load. A fix that improves one metric often worsens another.
- Test what the benchmark doesn't measure (concurrent load, slow consumers).

## 3. Layout and basics

- Backend: `src/` + `deploy/` folders.
- Always a SQL client/repository registry. The frontend always goes through API hooks.
- SQL does simple filtering and joins. No business logic, type conversion or hardcoded values.
- Batch writes, not row-by-row. Aggregated tables for long periods. Async DB calls.
- Schema changes: defaults for new not-null columns, SQL run before deploy, dependent services updated first.

## 4. Using AI

**Core idea:** use AI for everything mechanically expensive, but keep ownership of the decisions. The risk isn't bad AI code. It is decisions AI makes silently, and getting used to approving instead of choosing.

### 4.1 Standards

- AI code meets every standard above and **must adapt to existing design patterns**. This is the main thing.
- Clean up afterwards: noise comments, accurate docstrings/tooltips.
- Keep AI .md files (AGENTS.md, CLAUDE.md) updated.

### 4.2 Before: decide first

- Use AI on small, scoped sub-projects: plan/brainstorm, then scope out sub-projects, then implement them. **No full vibe-coding.**
- **High-stakes work: the human thinks first.** This covers money, permissions, distributed state, destructive operations, concurrency, external side effects, architecture and serious incidents. Write your own constraints, hypothesis, invariant, timeline or simplest design before opening AI.
- **Answer the open questions yourself**, or the AI answers them silently:
  - Same behavior as before?
  - Latency vs throughput?
  - Memory budget?
  - What is acceptable to lose?
- **Incidents: build the timeline yourself first.** Ask "which metric moved first?" before reading an AI analysis.

### 4.3 During: AI does the mechanical work

- **Routine work can be fully AI-assisted:** tests, boilerplate, repo exploration, docs, log/query analysis, comparing approaches.
- **Use AI as an adversary, not an answer machine.** Ask it to attack your design, falsify your hypothesis, or construct sequences that break your invariant.
- **Code is cheap: restart, don't salvage.** When an approach goes bad, write down what you learned and start a fresh agent. No sunk cost.

### 4.4 After: review

**Humans review ~1–5% of the code: the decisions. The rest is automated.**

**Automated review pipeline (the other 95–99%):**

- Formatter, linter and the build (zero warnings) enforce what tools can check in sections 2–3.
- AI review agents check the remaining rules from sections 1–3: naming, consistency, separation, strong types, comments, error handling, logging, SQL placement.
- A second agent reviews the first agent's work, repeated until the findings are clean.
- Tests, including load and failure tests for anything with queues, concurrency or external calls.

**The agent hands over with each change:**

- A short document: what it built, how the parts connect, why.
- A diagram of the flow (boxes and arrows) for structural changes.
- Its answer to ***"What did you decide that I did not tell you to decide?"***

**Human review (the 1–5%):**

- The high-stakes areas from 4.2, plus the agent's list of unrequested decisions.
- **Review the decision, not just the implementation.** State the business invariant from memory before approving. Clean code with sensible retries can still break the business rule.
- **External side effects:** is the call idempotent? Is a timeout safe to retry?
- **Explain it without the chat:** why it was chosen, which alternatives were rejected, which invariants it protects.
- **The human owns the workflow:** how work flows, who checks what, and what happens when something breaks.

### 4.5 Keeping skills sharp

- Now and then, debug or design ~15 minutes without AI to check that your mental model still matches the system.
- Value work that doesn't show as output: assumptions challenged, dangerous retries removed, features not built.

## Sources

- Recurring themes in 160 of my Azure DevOps PR review comments (2023-05 to 2026-11).
- My own code-quality notes.
- Devrim, "My Best Engineer Let AI Do His Job for 30 Days. On Day 27, He Found the Real Danger" (javascript.plainenglish.io, 2026-09-20).
- ZIRU, "I Barely Read My AI's Code Anymore. Here's What I Check Instead" (levelup.gitconnected.com, 2026-10-14).
