# Welcome to the Theseus Wiki!

# AI-Assisted Spec-Driven Development Workflow

## 1. Overview

This project adopts a **Spec-Driven Development (SDD)** workflow that separates software specification and implementation into two distinct phases.

The workflow uses two categories of AI tools:

1. **Foundation Models:** Responsible for requirements analysis, domain modeling, architectural planning, and specification development.
2. **Kiro CLI:** Responsible for translating approved specifications into working software, including implementation, testing, and verification.

The primary objective is to establish a clear separation between defining what the software should do and determining how that behavior should be implemented.

### Core Principle

> Specifications define the intended behavior and architectural constraints. Implementation agents translate those specifications into working software without independently redefining business requirements.

---

## 2. Development Lifecycle

The development lifecycle consists of five major phases.

```mermaid
flowchart LR
    A["1. REQUIREMENTS ANALYSIS<br/><b>Foundation Model</b><br/><br/>- Understand requirements<br/>- Identify business needs<br/>- Clarify ambiguities"]

    B["2. SPECIFICATION DESIGN<br/><b>Foundation Model</b><br/><br/>- Domain modeling<br/>- Architecture decisions<br/>- Technical specifications<br/>- Acceptance criteria"]

    C["3. SPECIFICATION REVIEW<br/><b>Human Review</b><br/><br/>- Validate requirements<br/>- Review architecture<br/>- Approve specifications"]

    D["4. IMPLEMENTATION<br/><b>Kiro CLI</b><br/><br/>- Generate implementation<br/>- Implement domain logic<br/>- Create automated tests<br/>- Resolve implementation issues"]

    E["5. VERIFICATION<br/><b>Kiro CLI + Human</b><br/><br/>- Run automated tests<br/>- Verify acceptance criteria<br/>- Review implementation<br/>- Validate architecture"]

    F(["ACCEPTANCE"])

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    classDef foundation fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef human fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef implementation fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef acceptance fill:#e9d5ff,stroke:#9333ea,color:#581c87

    class A,B foundation
    class C human
    class D implementation
    class E human
    class F acceptance
```

If implementation reveals a problem with the original specifications, the workflow returns to the specification phase for revision.

---

## 3. Phase Responsibilities

### Phase 1: Requirements Analysis

**Tool:** Foundation Model

The foundation model acts as a requirements analyst. Its responsibility is to understand the intended functionality before any implementation begins.

**Activities:**

* Analyze functional requirements.
* Identify non-functional requirements.
* Identify stakeholders and user expectations.
* Identify business rules.
* Discover ambiguities and conflicting requirements.
* Ask clarifying questions when necessary.

**Output:**

* Requirements documentation.
* Functional requirements.
* Non-functional requirements.
* Initial feature breakdown.

### Phase 2: Specification Design

**Tool:** Foundation Model

The foundation model acts as a software architect and domain analyst. It transforms the requirements into implementation-independent specifications.

**Activities:**

* Identify domain entities and value objects.
* Define aggregate boundaries and invariants.
* Identify domain services and domain events.
* Define application use cases.
* Establish architectural boundaries.
* Define component responsibilities.
* Specify interfaces and contracts.
* Define acceptance criteria.
* Break features into implementation tasks.

**Output:**

* Domain specifications.
* Architecture documentation.
* Technical specifications.
* Feature specifications.
* Implementation tasks.

Specifications should prioritize behavior, contracts, and constraints rather than prescribing unnecessary implementation details.

### Phase 3: Specification Review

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

The developer is the final authority on specification approval.

### Phase 4: Implementation

**Tool:** Kiro CLI

Kiro CLI acts as the implementation agent. It receives approved specifications and translates them into working software.

**Activities:**

* Read project-level instructions.
* Analyze relevant existing code.
* Review the approved specifications.
* Generate an implementation plan.
* Implement the required functionality.
* Write unit and integration tests.
* Run automated verification.
* Identify deviations from specifications.

**Implementation Rules:**

1. Do not independently redefine business requirements.
2. Follow established architectural conventions.
3. Preserve existing domain invariants.
4. Avoid unnecessary architectural changes.
5. Implement only the approved scope.
6. Report ambiguities or specification conflicts.
