Welcome to the Theseus Wiki!
<html><head></head><body><h1><span>AI-Assisted Spec-Driven Development Workflow</span></h1><h2><span>1. Overview</span></h2><p><span>This project adopts a Spec-Driven Development (SDD) workflow that separates software specification and implementation into two distinct phases.</span></p><p><span>The workflow uses two categories of AI tools:</span></p><ol start="1"><li><p><strong><span>Foundation Models:</span></strong><span> Responsible for requirements analysis, domain modeling, architectural planning, and specification development.</span></p></li><li><p><strong><span>Kiro CLI:</span></strong><span> Responsible for translating approved specifications into working software, including implementation, testing, and verification.</span></p></li></ol><p><span>The primary objective is to establish a clear separation between defining what the software should do and determining how that behavior should be implemented.</span></p><h3><span>Core Principle</span></h3><blockquote><p><span>Specifications define the intended behavior and architectural constraints. Implementation agents translate those specifications into working software without independently redefining business requirements.</span></p></blockquote><div><hr></div><h2><span>2. Development Lifecycle</span></h2><p><span>The development lifecycle consists of five major phases.</span></p><pre><code><span>┌───────────────────────────────┐
│     1. REQUIREMENTS ANALYSIS  │
│                               │
│       Foundation Model        │
│                               │
│  - Understand requirements   │
│  - Identify business needs   │
│  - Clarify ambiguities        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     2. SPECIFICATION DESIGN   │
│                               │
│       Foundation Model        │
│                               │
│  - Domain modeling            │
│  - Architecture decisions     │
│  - Technical specifications   │
│  - Acceptance criteria        │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     3. SPECIFICATION REVIEW   │
│                               │
│       Human Review            │
│                               │
│  - Validate requirements      │
│  - Review architecture        │
│  - Approve specifications     │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     4. IMPLEMENTATION         │
│                               │
│          Kiro CLI             │
│                               │
│  - Generate implementation   │
│  - Implement domain logic     │
│  - Create automated tests     │
│  - Resolve implementation    │
│    issues                     │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│     5. VERIFICATION           │
│                               │
│       Kiro CLI + Human        │
│                               │
│  - Run automated tests        │
│  - Verify acceptance criteria │
│  - Review implementation      │
│  - Validate architecture      │
└───────────────┬───────────────┘
                │
                ▼
          ACCEPTANCE</span></code></pre><p><span>If implementation reveals a problem with the original specifications, the workflow returns to the specification phase for revision.</span></p><div><hr></div><h2><span>3. Phase Responsibilities</span></h2><h3><span>Phase 1: Requirements Analysis</span></h3><p><strong><span>Tool:</span></strong><span> Foundation Model</span></p><p><span>The foundation model acts as a requirements analyst.</span></p><p><span>Its responsibility is to understand the intended functionality before any implementation begins.</span></p><p><span>Activities:</span></p><ul><li><p><span>Analyze functional requirements.</span></p></li><li><p><span>Identify non-functional requirements.</span></p></li><li><p><span>Identify stakeholders and user expectations.</span></p></li><li><p><span>Identify business rules.</span></p></li><li><p><span>Discover ambiguities and conflicting requirements.</span></p></li><li><p><span>Ask clarifying questions when necessary.</span></p></li></ul><p><span>Output:</span></p><ul><li><p><span>Requirements documentation.</span></p></li><li><p><span>Functional requirements.</span></p></li><li><p><span>Non-functional requirements.</span></p></li><li><p><span>Initial feature breakdown.</span></p></li></ul><h3><span>Phase 2: Specification Design</span></h3><p><strong><span>Tool:</span></strong><span> Foundation Model</span></p><p><span>The foundation model acts as a software architect and domain analyst.</span></p><p><span>It transforms the requirements into implementation-independent specifications.</span></p><p><span>Activities:</span></p><ul><li><p><span>Identify domain entities and value objects.</span></p></li><li><p><span>Define aggregate boundaries and invariants.</span></p></li><li><p><span>Identify domain services and domain events.</span></p></li><li><p><span>Define application use cases.</span></p></li><li><p><span>Establish architectural boundaries.</span></p></li><li><p><span>Define component responsibilities.</span></p></li><li><p><span>Specify interfaces and contracts.</span></p></li><li><p><span>Define acceptance criteria.</span></p></li><li><p><span>Break features into implementation tasks.</span></p></li></ul><p><span>Output:</span></p><ul><li><p><span>Domain specifications.</span></p></li><li><p><span>Architecture documentation.</span></p></li><li><p><span>Technical specifications.</span></p></li><li><p><span>Feature specifications.</span></p></li><li><p><span>Implementation tasks.</span></p></li></ul><p><span>Specifications should prioritize behavior, contracts, and constraints rather than prescribing unnecessary implementation details.</span></p><h3><span>Phase 3: Specification Review</span></h3><p><strong><span>Responsible:</span></strong><span> Human Developer</span></p><p><span>Specifications must be reviewed before implementation.</span></p><p><span>Review checklist:</span></p><ul><li><span><input></span><div><p><span>Requirements accurately represent the intended functionality.</span></p></div></li><li><span><input></span><div><p><span>Business rules are explicitly documented.</span></p></div></li><li><span><input></span><div><p><span>Domain boundaries are reasonable.</span></p></div></li><li><span><input></span><div><p><span>Architectural constraints are respected.</span></p></div></li><li><span><input></span><div><p><span>Acceptance criteria are testable.</span></p></div></li><li><span><input></span><div><p><span>Dependencies are identified.</span></p></div></li><li><span><input></span><div><p><span>Implementation tasks are sufficiently scoped.</span></p></div></li><li><span><input></span><div><p><span>No unresolved critical ambiguities remain.</span></p></div></li></ul><p><span>The developer is the final authority on specification approval.</span></p><h3><span>Phase 4: Implementation</span></h3><p><strong><span>Tool:</span></strong><span> Kiro CLI</span></p><p><span>Kiro CLI acts as the implementation agent.</span></p><p><span>It receives approved specifications and translates them into working software.</span></p><p><span>Activities:</span></p><ul><li><p><span>Read project-level instructions.</span></p></li><li><p><span>Analyze relevant existing code.</span></p></li><li><p><span>Review the approved specifications.</span></p></li><li><p><span>Generate an implementation plan.</span></p></li><li><p><span>Implement the required functionality.</span></p></li><li><p><span>Write unit and integration tests.</span></p></li><li><p><span>Run automated verification.</span></p></li><li><p><span>Identify deviations from specifications.</span></p></li></ul><p><span>Implementation rules:</span></p><ol start="1"><li><p><span>Do not independently redefine business requirements.</span></p></li><li><p><span>Follow established architectural conventions.</span></p></li><li><p><span>Preserve existing domain invariants.</span></p></li><li><p><span>Avoid unnecessary architectural changes.</span></p></li><li><p><span>Implement only the approved scope.</span></p></li><li><p><span>Report ambiguities or specification conflicts.</span></p></li><li><p><span>Do not silently modify approved specifications.</span></p></li></ol><p><span>If implementation requires changing a business rule or architectural decision, request specification revision.</span></p><h3><span>Phase 5: Verification and Acceptance</span></h3><p><strong><span>Tools:</span></strong><span> Kiro CLI and Human Developer</span></p><p><span>The implementation must be verified against the approved specifications.</span></p><p><span>Verification activities:</span></p><ul><li><p><span>Execute automated tests.</span></p></li><li><p><span>Verify acceptance criteria.</span></p></li><li><p><span>Check domain invariants.</span></p></li><li><p><span>Validate integration contracts.</span></p></li><li><p><span>Review architectural compliance.</span></p></li><li><p><span>Inspect generated code.</span></p></li><li><p><span>Identify missing functionality.</span></p></li></ul><p><span>Acceptance checklist:</span></p><ul><li><span><input></span><div><p><span>All acceptance criteria are satisfied.</span></p></div></li><li><span><input></span><div><p><span>Unit tests pass.</span></p></div></li><li><span><input></span><div><p><span>Integration tests pass where applicable.</span></p></div></li><li><span><input></span><div><p><span>No unintended architectural violations exist.</span></p></div></li><li><span><input></span><div><p><span>Implementation matches the approved specification.</span></p></div></li><li><span><input></span><div><p><span>Human code review is complete.</span></p></div></li></ul><p><span>Once verified, the implementation can be merged into the main development branch.</span></p><div><hr></div><h2><span>4. Specification Management</span></h2><p><span>All approved specifications must be version-controlled alongside the source code.</span></p><p><span>Suggested repository structure:</span></p><pre><code><span>project/
│
├── .kiro/
│   ├── specs/
│   │   ├── manuscript/
│   │   │   ├── requirements.md
│   │   │   ├── design.md
│   │   │   └── tasks.md
│   │   │
│   │   └── project-management/
│   │       ├── requirements.md
│   │       ├── design.md
│   │       └── tasks.md
│   │
│   └── steering/
│       ├── product.md
│       ├── tech.md
│       └── structure.md
│
├── docs/
│   ├── requirements/
│   ├── domain/
│   ├── architecture/
│   └── decisions/
│
├── src/
│
├── tests/
│
├── AGENTS.md
└── README.md</span></code></pre><p><span>The </span><code><span>.kiro/</span></code><span> directory contains Kiro-specific instructions and specifications.</span></p><p><span>The </span><code><span>docs/</span></code><span> directory contains broader project documentation that should remain understandable independently of any particular AI development tool.</span></p><p><span>Avoid duplicating the same authoritative specification in multiple locations.</span></p><div><hr></div><h2><span>5. Specification Change Management</span></h2><p><span>Specifications are version-controlled artifacts and must evolve alongside the implementation.</span></p><p><span>Changes to approved specifications should follow this process:</span></p><ol start="1"><li><p><span>Identify the requirement or architectural decision that needs revision.</span></p></li><li><p><span>Use a foundation model to analyze the proposed change.</span></p></li><li><p><span>Evaluate its impact on existing features and domain behavior.</span></p></li><li><p><span>Revise the affected specifications.</span></p></li><li><p><span>Review and approve the changes.</span></p></li><li><p><span>Use Kiro CLI to implement the approved revisions.</span></p></li><li><p><span>Run the necessary tests and verification.</span></p></li></ol><p><span>Implementation agents must not silently change approved requirements.</span></p><div><hr></div><h2><span>6. Git and Version Control</span></h2><p><span>Specifications, Kiro instructions, and implementation code should be maintained in the same repository.</span></p><p><span>This provides:</span></p><ul><li><p><span>Traceability between requirements and implementation.</span></p></li><li><p><span>Historical records of architectural decisions.</span></p></li><li><p><span>Reproducibility of development conventions.</span></p></li><li><p><span>Easier onboarding for developers.</span></p></li><li><p><span>Consistent instructions for AI coding agents.</span></p></li><li><p><span>Reviewable specification changes through pull requests.</span></p></li></ul><p><span>Recommended commit organization:</span></p><pre><code><span>docs: define manuscript requirements
docs: establish manuscript domain model
spec: add manuscript creation feature
spec: revise manuscript validation rules
feat: implement manuscript creation
test: add manuscript creation tests</span></code></pre><p><span>Avoid committing:</span></p><ul><li><p><span>API keys.</span></p></li><li><p><span>Authentication tokens.</span></p></li><li><p><span>Personal credentials.</span></p></li><li><p><span>Machine-specific configuration.</span></p></li><li><p><span>Temporary agent state.</span></p></li><li><p><span>Sensitive local environment files.</span></p></li></ul><div><hr></div><h2><span>7. Operating Principles</span></h2><p><span>The following principles govern the entire workflow.</span></p><h3><span>Separation of Responsibilities</span></h3><p><span>Foundation models define intended behavior and constraints. Kiro CLI implements them.</span></p><h3><span>Specification First</span></h3><p><span>Implementation should not begin until the relevant requirements and acceptance criteria are sufficiently clear.</span></p><h3><span>Human Authority</span></h3><p><span>AI-generated specifications and implementations must be reviewed. The developer retains final authority over architectural and business decisions.</span></p><h3><span>Traceability</span></h3><p><span>Every implementation should be traceable to an approved specification or task.</span></p><h3><span>Iterative Development</span></h3><p><span>Specifications are not immutable. They can evolve when new requirements, technical constraints, or domain discoveries emerge.</span></p><h3><span>Verification Before Acceptance</span></h3><p><span>Generated code is not considered complete merely because it compiles. It must satisfy the approved acceptance criteria.</span></p><div><hr></div><h2><span>8. Definition of Done</span></h2><p><span>A feature is considered complete when:</span></p><ol start="1"><li><p><span>Its requirements have been documented.</span></p></li><li><p><span>Its specifications have been reviewed and approved.</span></p></li><li><p><span>Its implementation has been completed.</span></p></li><li><p><span>Automated tests have been written and executed.</span></p></li><li><p><span>Acceptance criteria have been satisfied.</span></p></li><li><p><span>Architectural compliance has been reviewed.</span></p></li><li><p><span>Changes have passed human review.</span></p></li><li><p><span>Relevant documentation has been updated.</span></p></li></ol><div><hr></div><h2><span>9. Summary</span></h2><p><span>This workflow establishes a disciplined AI-assisted development process.</span></p>
Responsibility | Primary Tool
-- | --
Requirements analysis | Foundation Model
Domain modeling | Foundation Model
Architecture planning | Foundation Model
Specification authoring | Foundation Model
Specification approval | Human Developer
Implementation planning | Kiro CLI
Code implementation | Kiro CLI
Test generation | Kiro CLI
Automated verification | Kiro CLI
Final acceptance | Human Developer

<p><span>The ultimate goal is to use AI for both architectural reasoning and implementation while maintaining a clear boundary between specification authority and implementation responsibility.</span></p></body></html>