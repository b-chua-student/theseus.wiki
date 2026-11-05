## Layered Architecture
### Why Layers Exist
Code that does HTTP handling, business rules, and database calls is hard to test and hard to change. Layers separate *what the business means* from *how we deliver or store it*.
### Our Layers
```mermaid
    block-beta
    columns 1
	block:api["API Layer"]
	    HTTP
	    Flask
	    Pydantic
	end
	space
	block:application["Application Layer"]
		Services
		Ports
	end
	space
	block:domain["Domain Layer"]
		Aggregates
		Entities
		value_objects["Value Objects"]
		domain_events["Domain Events"]
		domain_errors["Domain Errors"]
		Ports
	end
	space
	block:infrastructure["Application Layer"]
		Adapters
	end
    api --> application
    application --> domain
    infrastructure --> domain
```
### Layer Responsibilities
**API layer** translates HTTP into service calls and back. It validates <em>shape</em> (is <code>title</code> a string of 1-256 chars?) and nothing else.</p>
<ul>
<li>Flask used </li>
</ul>
<pre><code class="language-python">@manuscript_bp.patch("/&#x3C;manuscript_id>/title")
@login_required
def rename_manuscript(project_id: str, manuscript_id: str):
    body = RenameManuscriptRequest.model_validate(request.get_json(silent=True) or {})
    container = current_app.extensions["container"]
    container.manuscript.rename.execute(
        manuscript_id=manuscript_id,
        new_title=body.title,
    )
    return "", 204
</code></pre>
<p><strong>Application layer (services)</strong> is one class per use case. It loads aggregates, calls domain methods, saves, and publishes events. It contains <strong>no business rules</strong> itself.</p>
<pre><code class="language-python">class RenameManuscriptService:
    def __init__(self, repository: ManuscriptRepository) -> None:
        self._repository = repository

    def execute(self, manuscript_id: str, new_title: str) -> None:
        valid_id = ManuscriptId.from_str(manuscript_id)
        valid_title = ManuscriptTitle(new_title)
        manuscript = self._repository.get_by_id(valid_id)
        if manuscript is not None:
            manuscript.rename(valid_title)
            self._repository.save(manuscript)
</code></pre>
<p><strong>Domain layer</strong> holds the rules. It imports nothing from Flask, databases, or other layers.</p>
<p><strong>Infrastructure layer</strong> implements the interfaces the domain and services need (repositories, queues, hashers).</p>
<h3 data-heading="The dependency rule">The dependency rule</h3>
<blockquote>
<p>Dependencies point <strong>inward</strong>. The domain knows nothing about services, API, or infrastructure.</p>
</blockquote>
<ul>
<li>Domain imports: only other domain code and the standard library.</li>
<li>Services import: domain models and <em>ports</em> (abstract interfaces).</li>
<li>API imports: services (through the container) and request models.</li>
<li>Adapters import: ports and domain models, plus their libraries (argon2, Faker, etc.).</li>
</ul>
<h3 data-heading="Do and don&#x27;t">Do and don't</h3>

Do | Don't
-- | --
Put "a heading cannot be blank" in the Heading value object | Check it in the route
Let routes call container.x.y.execute(...) | Let routes touch repositories
Keep services thin | Put if business logic in services


<h3 data-heading="Exercise">Exercise</h3>
<p>Find one place where a rule is checked in the wrong layer. <em>(Hint: look at <code>Project.transfer_ownership</code> and <code>ProjectName</code> length messages.)</em></p>

## Bounded contexts

### What is a context?

A **bounded context** is a boundary inside which a word has one precise meaning and one model.

The word **"Project"** and **"Source"** mean different things in different places:

- In `project`, a Project has an owner, members, and settings.
- In `manuscript`, a project is only an ID that manuscripts belong to.
- In `assistant`, a project is only an ID used to scope search.
- In `src_lib`, a source belongs to a project through a UUID.

Each context has its **own** `ProjectId` class. That duplication is intentional. It stops one context's rules from leaking into another.

### Our folder shape (per context)

```
domain/manuscript/
  api/              routes, request models, API errors
  models/           aggregates, entities, value_objects, events, errors
  services/         use cases
  infrastructure/
    ports/          abstract interfaces
    adapters/       concrete implementations
```

The composition wiring for each context lives in `bootstrap/contexts/<context>/module.py`.

### Rules of thumb for contexts

1. A context owns its data. No other context reads or writes its tables.
2. A context exposes a **small public surface** (module, DTOs, events). Everything else is private.
3. Contexts reference each other by **ID only**, never by object.
4. If two things always change together under one rule, they belong in one context.

### Common beginner mistake

Sharing one big `Project` class across the whole app. Don't. Give each context only the fields it needs.
