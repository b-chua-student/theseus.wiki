<html><head></head><body><h1>Bounded Contexts</h1>
<h2>What is it?</h2>
<p>A <strong>context</strong> is a self-contained part of the app with its own models, rules, and vocabulary.</p>
<p><strong>Analogy:</strong> A university has separate offices: Registrar, Library, Cashier. Each keeps its own records and rules. The word "student" means something slightly different in each office.</p>
<h2>Contexts in our project</h2>

Context | Folder | Job
-- | -- | --
Identity | domain/identity | Users, login, registration
Project | domain/project | Thesis projects, members, ownership
Manuscript | domain/manuscript | Thesis documents and sections
Source Library (src_lib) | domain/src_lib | Reference sources (papers, PDFs)
Assistant | domain/assistant | Indexing text so an AI can search it
Revision History | domain/revision_history | Versions/branches of a manuscript


<h2>Same word, different meaning</h2>
<p><code>ProjectId</code> exists in <strong>three</strong> contexts (project, manuscript, assistant). Each is its own class.</p>
<pre><code class="language-python"># manuscript/models/value_objects.py
class ProjectId: ...   # "which project owns this manuscript"

# assistant/models/value_objects.py
class ProjectId: ...   # "which project does this indexed doc belong to"
</code></pre>
<p>They look alike but are <strong>not shared</strong>. That keeps contexts independent.</p>
<h2>Folder layout inside a context</h2>
<pre><code>domain/manuscript/
  models/          # aggregates, entities, value objects, events, errors
  services/        # use cases (CreateManuscriptService...)
  infrastructure/  # ports (interfaces) + adapters (implementations)
  api/             # Flask routes, request schemas
</code></pre>
<h2>Wiring</h2>
<p><code>bootstrap/contexts/&lt;name&gt;/module.py</code> builds each context's services. <code>container.py</code> collects them all.</p>
<h2>Why bother?</h2>
<ul>
<li>Change one context without breaking others.</li>
<li>Smaller, easier-to-understand code.</li>
<li>Teams can work on different contexts in parallel.</li>
</ul></body></html>

# Cross-Context Communication

## The problem
Contexts must stay separate, but sometimes one needs to react to another.
Example: when a user adds a **source**, the **assistant** must index it.

## Bad way: direct calls
```python
# Source Library calling Assistant directly  ❌
class AddSourceService:
    def execute(...):
        ...
        assistant_service.index(source)   # now src_lib depends on assistant
```
Now the contexts are glued together.

## Good way: announce, don't call
Source Library shouts "a source was added!" and moves on. Whoever cares, listens.

**Analogy:** A school bulletin board. The Registrar posts "Enrollment closed." The Cashier and the Library read it and act. The Registrar never phones them.

## How it works in our code
```
AddSourceService
   │  1. saves Source
   │  2. publisher.publish(source.pull_events())
   ▼
InProcessEventBus   ← the bulletin board
   │
   ▼
OnSourceAdded (assistant context)   ← anti-corruption layer
   │  creates IndexedDocument, enqueues index job
   ▼
IndexJobQueue → IngestionWorker
```

## Who talks to whom
| Event (from) | Handler (in Assistant) | Reaction |
|---|---|---|
| `SourceAdded` (src_lib) | `OnSourceAdded` | create IndexedDocument + enqueue |
| `SourceRemoved` (src_lib) | `OnSourceRemoved` | mark document stale |
| `ManuscriptSaved` (manuscript) | `OnManuscriptSaved` | create/mark stale + enqueue |

---

# Context Mapping Patterns
A **context map** describes *how* two contexts relate. These are the common patterns.

## 1. Published Language
A **shared, documented format** two contexts use to talk. Both sides agree on it.

**Analogy:** English at an airport. Pilots from any country use it so everyone understands.

In our code, the published language is:
- **Events:** `SourceAdded`, `SourceRemoved`, `ManuscriptSaved`
- **DTOs:** `UserDTO` (identity)

```python
@dataclass(frozen=True)
class ManuscriptSaved:
    manuscript_id: UUID   # plain UUIDs, no internal classes
    project_id: UUID
    section_id: UUID
    body: str
```
Notice: only plain types (`UUID`, `str`). No `Manuscript` aggregate leaks out.
(`SourceAdded` currently carries a `SourceId` value object, which makes consumers depend on a `src_lib` class. Plain `UUID` would be cleaner.)

## 2. Open Host Service (OHS)
A context offers a **stable, public interface** for anyone to use, instead of custom deals per consumer.

**Analogy:** A bank's ATM. Same buttons for every customer. The bank doesn't build a special machine for each person, and customers never walk into the vault.

Our example is the **Identity context**:
```python
# domain/identity/api.py
@dataclass(frozen=True)
class UserDTO:
    id: str
    display_name: str
    email: str

class IdentityAPI(Protocol):
    def get_user(self, user_id: str) -> UserDTO | None: ...
    def get_users(self, user_ids: list[str]) -> list[UserDTO]: ...
```
- Other contexts ask `IdentityAPI` for users.
- They get a `UserDTO`, **never** the `User` aggregate (no `password_hash` leak).
- `InMemoryIdentityAPI` is the implementation; it converts `User` → `UserDTO`.

```
Project context ──► IdentityAPI (OHS) ──► Identity internals
                       returns UserDTO       (User, repositories)
```

OHS = **pull** (ask when you need). Events = **push** (told when something happens).

## 3. Anti-Corruption Layer (ACL)
A **translator** at the border. It converts another context's language into your own, so their model doesn't "corrupt" yours.

**Analogy:** A tour interpreter. The tourist (other context) speaks one language, the locals (your domain) another. The interpreter translates so neither has to change.

Our event handlers are ACLs:
```python
# assistant/services/handlers/on_source_added.py
class OnSourceAdded:
    def __call__(self, event: SourceAdded) -> None:
        doc_ref_id = DocumentRefId(event.source_id.value)   # their SourceId → our DocumentRefId
        ...
        IndexedDocument.create(
            title=IndexedDocumentTitle(event.file_ref),     # their file_ref → our title
            doc_ref_id=doc_ref_id,
            project_id=ProjectId(event.project_id),         # their UUID → our ProjectId
        )
```
Translation table:

| Their term (Source Library) | Our term (Assistant) |
|---|---|
| `Source` | `IndexedDocument` |
| `SourceId` | `DocumentRefId` |
| `file_ref` | `IndexedDocumentTitle` (placeholder) |
| removed | `mark_stale()` |

Same for `OnManuscriptSaved`: `manuscript_id` → `DocumentRefId`.

The Assistant never calls `Source` methods or uses `Source` fields. If Source Library renames things, **only the handler changes**.

The Identity `InMemoryIdentityAPI._to_dto` does the same job in the other direction: it protects consumers from internal `User` changes.

## 4. Customer / Supplier
Upstream (**supplier**) provides; downstream (**customer**) consumes. The customer can *ask* for changes, and the supplier plans for them.

**Analogy:** A restaurant and its vegetable farm. The restaurant asks for smaller carrots; the farm tries to accommodate.

- Supplier: Source Library, Manuscript, Identity
- Customer: Assistant

## 5. Conformist
Downstream **accepts** upstream's model as-is, with no translation and no say.

**Analogy:** Following a recipe exactly because you have no way to change it.

If `OnSourceAdded` used `SourceId` directly everywhere in Assistant, Assistant would be a conformist. An ACL is the opposite choice.

## 6. Shared Kernel
Two contexts **share a small piece of code** and must change it together.

**Analogy:** Roommates sharing a fridge. Convenient, but you must agree on the rules.

Our accidental shared kernel:
- `domain/shared/errors.py` (`DomainError`)
- `domain/shared/clock.py` (`now()`)
- `EventPublisher` and `InProcessEventBus`, which live in `src_lib` but are imported by `manuscript` and `assistant`.

Keep shared kernels **tiny**. Consider moving `EventPublisher` into `domain/shared/`, since it isn't really about sources.

## 7. Separate Ways
Contexts don't integrate at all. Fine when no one needs the other.

Today: **Project** and **Source Library** don't talk, except by passing a `project_id` UUID.

---

## Summary Table
| Pattern | Plain meaning | In our project |
|---|---|---|
| Published Language | Agreed message format | Events, `UserDTO` |
| Open Host Service | Public front desk | `IdentityAPI` |
| Anti-Corruption Layer | Translator at the border | `OnSourceAdded`, `OnManuscriptSaved` |
| Customer / Supplier | Provider and consumer | Source/Manuscript → Assistant |
| Conformist | Accept their model | (avoided via ACL) |
| Shared Kernel | Shared code | `domain/shared`, `EventPublisher` |
| Separate Ways | No integration | Project ↔ Source Library |

## Context map
```
 Identity ──OHS + DTO──► Project, Manuscript (ask for users)

 Source Library ──events──► [ACL] ──► Assistant
 Manuscript     ──events──► [ACL] ──►
```
(upstream on the left, downstream on the right)

## Rules of thumb
- The publisher **doesn't know** who listens.
- Listeners import the **event class**, never the other context's services or aggregates.
- Put an **ACL** in every downstream handler; translate right at the door.
- Expose an **OHS** (API + DTO) for questions, **events** for announcements.
- Send plain types (`UUID`, `str`, DTOs) across borders, never aggregates.
- `container.py` creates the bus first so handlers subscribe **before** anything publishes.

## Trade-off
Less coupling, but flow is harder to trace. Look for `subscribe(...)` in `assistant/module.py` to see the event map.
