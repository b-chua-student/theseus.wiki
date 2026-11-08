# Welcome to the Theseus Wiki!

## AI-Assisted Spec-Driven Development Workflow

### 1. Overview

This project adopts a **Spec-Driven Development (SDD)** workflow that separates software specification and implementation into two distinct phases.

The workflow uses two categories of AI tools:

1. **Foundation Models:** Responsible for requirements analysis, domain modeling, architectural planning, and specification development.
2. **Kiro CLI:** Responsible for translating approved specifications into working software, including implementation, testing, and verification.

The primary objective is to establish a clear separation between defining what the software should do and determining how that behavior should be implemented.

A secondary objective is **context and credit efficiency**. Persistent rules live in steering files, specs are the source of truth, and subagents handle broad exploration.

#### Core Principle

> Specifications define the intended behavior and architectural constraints. Implementation agents translate those specifications into working software without independently redefining business requirements.

---

### 2. Development Lifecycle

Project Setup (Phase 0) is a one-time activity. After setup, the recurring development lifecycle follows the six stages shown below. These stages map to Phases 1–5 in the phase responsibilities: task breakdown is included in Specification Design.

```mermaid
flowchart LR
    A["1. REQUIREMENTSFoundation Model- Functional requirements- Non-functional requirements- Business rules- Clarify ambiguities"]

    B["2. DESIGNFoundation Model- Domain modeling- Architecture decisions- Interfaces and contracts- Acceptance criteria"]

    C["3. TASKSFoundation Model- Break design into tasks- Scope each task- Identify dependencies- Write tasks.md"]

    D["4. SPEC REVIEWHuman Review- Validate requirements- Review design- Approve tasks"]

    E["5. IMPLEMENTATIONKiro CLI- Implement tasks- Write automated tests- Run ruff, mypy, pytest- Report spec conflicts"]

    F["6. VERIFICATIONKiro CLI + Human- Trust subagent test results- Verify acceptance criteria- Human spot-checks"]

    G(["ACCEPTANCE"])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    E -. "spec problem found" .-> B

    classDef foundation fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef implementation fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef acceptance fill:#e9d5ff,stroke:#9333ea,color:#581c87

    class A,B,C foundation
    class D human
    class E implementation
    class F human
    class G acceptance
```

If implementation reveals a problem with the original specifications, the workflow returns to the specification phase for revision.

---

### 3. Steering

Steering files live in `.kiro/steering/`. They are the persistent rules layer that Kiro loads automatically.

**Rule of thumb:**

- Rules you decide go in steering.
- Facts discovered in code go in `repo-findings.md`.

#### Steering Files

| File | Contents | Inclusion |
| --- | --- | --- |
| `product.md` | What the product is, who uses it, current scope. Max 5 lines. | Always |
| `tech.md` | Language and framework versions, lint/type/test commands, libraries to use and avoid. Max 10 lines. | Always |
| `workflow.md` | Read order, exploration limits, check commands, subagent delegation, batching, task-tracking. | Always |
| `structure.md` | Folder layout, rule per layer, naming, tests mirror source paths. Max 15 lines. | Auto |
| `testing.md` | Test framework, fixture location, naming, what to mock. | fileMatch (`tests/**`) |

#### Inclusion Modes

| Mode | Loads | Use for |
| --- | --- | --- |
| Always | Every session | Rules needed before exploration starts |
| Auto | When the request matches the file's description | Rules tied to a kind of task |
| fileMatch | When matching files are open | Rules tied to specific paths |
| Manual | When invoked explicitly | Rare workflows such as migrations or releases |

**Notes:**

- Always-included files cost tokens every session. Keep the total under about 50 lines.
- Auto files need a `name` and a precise `description`. A vague description means the file never triggers or triggers wrongly.
- Auto can miss. If a rule must never be skipped, use Always.

---

### 4. Phase Responsibilities

#### Phase 0: Project Setup

**Responsible:** Human Developer, with Kiro CLI

Setup runs once per project and again only when conventions change.

**Activities:**

- Create the steering files listed in Section 3.
- For an empty repo, write target conventions into `structure.md`. Do not create a sample domain.
- Build one real, thin feature first and let it become the reference.
- Once code exists, ask Kiro to use context-gatherer to write `repo-findings.md`. If the repository is still empty, create it after the first real feature establishes the project's conventions.

**Output:**

- Steering files.
- `repo-findings.md` (once code exists and its structure or conventions can be documented).

#### Phase 1: Requirements Analysis

**Tool:** Foundation Model

The foundation model acts as a requirements analyst. Its responsibility is to understand the intended functionality before any implementation begins.

**Activities:**

- Analyze functional requirements.
- Identify non-functional requirements.
- Identify stakeholders and user expectations.
- Identify business rules.
- Discover ambiguities and conflicting requirements.
- Ask clarifying questions when necessary.

**Output:**

- Requirements documentation.
- Functional requirements.
- Non-functional requirements.
- Initial feature breakdown.

#### Phase 2: Specification Design

**Tool:** Foundation Model

The foundation model acts as a software architect and domain analyst. It transforms the requirements into implementation-independent specifications.

**Activities:**

- Identify domain entities and value objects.
- Define aggregate boundaries and invariants.
- Identify domain services and domain events.
- Define application use cases.
- Establish architectural boundaries.
- Define component responsibilities.
- Specify interfaces and contracts.
- Define acceptance criteria.
- Break features into implementation tasks.

**Output:**

- Domain specifications.
- Architecture documentation.
- Technical specifications.
- Feature specifications.
- Implementation tasks (`tasks.md`).

Specifications should prioritize behavior, contracts, and constraints rather than prescribing unnecessary implementation details.

#### Phase 3: Specification Review

**Responsible:** Human Developer

Specifications must be reviewed before implementation.

**Review Checklist:**

- [ ] Requirements accurately represent the intended functionality.
- [ ] Business rules are explicitly documented.
- [ ] Domain boundaries are reasonable.
- [ ] Architectural constraints are respected.
- [ ] Acceptance criteria are testable.
- [ ] Dependencies are identified.
- [ ] Implementation tasks are sufficiently scoped.
- [ ] No unresolved critical ambiguities remain.
- [ ] Steering files are current.
- [ ] If `repo-findings.md` exists, it reflects the current structure, conventions, and relevant test patterns.
- [ ] `validate_spec_format` passes, run only if unsure.

The developer is the final authority on specification approval.

#### Phase 4: Implementation

**Tool:** Kiro CLI

Kiro CLI acts as the implementation agent. It receives approved specifications and translates them into working software.

**Activities:**

- Read `tasks.md` first. If `repo-findings.md` exists, read it as the repository context reference. If it does not exist or is clearly stale, use context-gatherer for targeted exploration and update it when useful.
- Read other spec files on demand only.
- Read at most 2 reference files for conventions.
- Generate an implementation plan.
- Implement the required functionality.
- Write unit and integration tests.
- Run the lint, type-check, and test commands defined in `tech.md` once after changes.
- Identify deviations from specifications.

**Implementation Rules:**

1. Do not independently redefine business requirements.
2. Follow established architectural conventions.
3. Preserve existing domain invariants.
4. Avoid unnecessary architectural changes.
5. Implement only the approved scope.
6. Report ambiguities or specification conflicts.

**Context Efficiency Rules:**

7. No directory listings unless a path is unknown.
8. Do not re-map the repo when current `repo-findings.md` covers the relevant area. If it is missing or stale, use targeted exploration and refresh it.
9. Do not inspect framework internals or type stubs. Write the code, run mypy, fix what it flags.
10. Skip baseline test runs.
11. Use context-gatherer for broad codebase exploration and expect a compact summary back.

#### Subagent Delegation

- Use context-gatherer for broad exploration so the main context stays lean.
- Pass 2-3 context files per subagent: the spec, the target code, and `repo-findings.md` when it exists and is relevant.
- Trust subagent reports on ruff, mypy, and tests.
- Avoid duplicating a subagent's file-by-file review. The human developer should still spot-check critical changes against the acceptance criteria.

#### Task Batching

- Batch related tasks in one request, for example "implement tasks 2.1 and 2.2".
- Skip task-tracking tools (`taskList`, `taskUpdate`, `taskGet`) for small jobs.

#### Source of Truth

- Specs are the source of truth and are referenced by path.
- Kiro reads only the spec files needed for the current task.

#### Phase 5: Verification

**Responsible:** Kiro CLI and Human Developer

**Activities:**

- The implementation agent or subagent runs ruff, mypy, and tests, then reports the results.
- The human developer reviews the reported results rather than rerunning successful checks without reason.
- The human developer verifies acceptance criteria and spot-checks critical files.
- Validate architecture against the specifications.

---

### 5. Build Procedure

How Kiro CLI builds an approved task. Follow the steps in order.

#### Step 1: Start

- Read `tasks.md`. Read `repo-findings.md` if it exists and is relevant; if it is missing or stale, use targeted exploration or context-gatherer.
- Pick the tasks to build. Batch related tasks into one request, for example 2.1 and 2.2.
- Read other spec files only when a task needs them.

#### Step 2: Explore (only if needed)

- Path known: go straight to it. No directory listings.
- Path unknown: one targeted listing.
- Unfamiliar area: delegate to the context-gatherer subagent and use its summary.
- Read at most 2 reference files for conventions.
- Never inspect framework internals, type stubs, or installed library source.

#### Step 3: Build

- Small task: implement directly.
- Large or multi-file task: dispatch a subagent.
  - Pass 2-3 files: the spec, the target code, and `repo-findings.md` when it exists and is relevant.
  - Include the task IDs and the check commands in the prompt.
- Write the code first. Let mypy find type problems.
- Implement only the approved scope.

#### Step 4: Check

- Run the lint, type-check, and test commands defined in `tech.md` once each after changes. For example, the commands may be `ruff check backend/`, `mypy backend/`, and `pytest backend/` when `backend/` is the project's configured source path.
- Fix what breaks, then re-run only the failing check.
- No baseline run before changes.
- If a subagent built it, use its check report rather than rerunning successful checks. The human developer may still inspect critical files and acceptance criteria.

#### Step 5: Report

- List tasks completed and check results.
- List deviations from the spec.
- List ambiguities or spec conflicts.
- On a spec conflict, stop and return to Design. Do not redefine requirements.

#### Build Do and Don't

| Do  | Don't |
| --- | --- |
| Trust `repo-findings.md` | Re-map the repo |
| Delegate broad exploration | Browse file by file |
| Pass 2-3 files to subagents | Pass 10 files |
| Write code, then run mypy | Pre-investigate framework internals |
| Run checks once after changes | Run a baseline first |
| Batch tasks | Send one task per request |
| Skip task-tracking for small jobs | Update status for every task |
| Validate spec format only if unsure | Validate by default |

---

### 6. Maintenance

- Review steering when conventions change.
- Keep `repo-findings.md` under about 40 lines.
- Cover repository structure, conventions, one example file per layer, and test patterns.
- Refresh `repo-findings.md` when the structure, architectural conventions, or relevant implementation and test patterns change.
- Prune steering files when they grow. Always-included files stay under about 50 lines total.
- Move rarely needed rules from Always to Auto, fileMatch, or Manual.

---

### 7. Credit Efficiency Summary

1. Steering holds decided rules. `repo-findings.md` holds discovered facts.
2. Always-include only what every session needs.
3. Read `tasks.md` first and `repo-findings.md` when it exists and is relevant. Read other spec files on demand.
4. Delegate broad exploration to context-gatherer.
5. Pass 2-3 files to subagents.
6. Use subagent reports to avoid duplicate checks and reviews. Human spot-checks of critical changes are still required.
7. Batch tasks. Skip task-tracking for small jobs.
8. Write code, then run mypy. Don't pre-investigate internals.
9. Skip baseline test runs. Run checks once after changes.
10. Validate spec format only if unsure.

---

### Appendix A: Developer Guidelines — Working With Kiro

How developers should drive Kiro. Agent behavior lives in workflow.md.

#### Starting a Session

- Work in a normal chat session. Skip the task orchestrator for implementation.
- Reference specs by path, for example “implement tasks 2.1 and 2.2 from .kiro/specs/<feature>/tasks.md”.
- Don’t paste spec contents into the chat.
- Batch related tasks in one message. Each turn has fixed overhead.

#### Keeping Context Lean

- Keep repo-findings.md current so Kiro doesn’t re-explore the repo.
- Point Kiro at the 2-3 files that matter instead of “look around the codebase”.
- For unfamiliar areas, ask Kiro to use context-gatherer and return a summary.
- Don’t ask Kiro to read all spec files up front. tasks.md and repo-findings.md are enough to start.

#### Delegating to Subagents

- Use subagents for heavy lifting such as exploration, large implementations, and test writing.
- Give each subagent the spec, the target code, and repo-findings.md. Don’t send more than 3 files.
- Group independent tasks into one subagent request.

#### Verifying Work

- Trust subagent reports on ruff, mypy, and pytest. Don’t ask Kiro to re-run them or re-read created files.
- Spot-check key files yourself against the acceptance criteria.
- Ask for the check commands to run once, after changes. Skip baseline runs.

#### Avoiding Unneeded Spend

- Skip validate_spec_format unless you’re unsure of the spec’s structure.
- Don’t ask Kiro to inspect framework internals. Let mypy flag the errors, then fix them.
- If Kiro hits a spec problem, go back to the Design phase. Don’t let the agent work around it.

#### When to Update Steering

- Convention changed: update structure.md or tech.md.
- Kiro repeats the same mistake: add one line to workflow.md.
- Structure changed: refresh repo-findings.md.
- A steering file keeps growing: prune it or move it from Always to Auto.