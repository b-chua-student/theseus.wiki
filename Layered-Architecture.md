## Layered Architecture
### Why Layers Exist

Code that does HTTP handling, business rules, and database calls is hard to test and hard to change. Layers separate *what the business means* from *how we deliver or store it*.
### Our Layers

A **layer** is a group of code with one job. Splitting code into layers keeps each part small, easy to test, and easy to change.

<img width="695" height="814" alt="image" src="https://github.com/user-attachments/assets/2ae9d741-4533-46ef-adc4-7584ed0319f2" />

### API layer

**Job:** talk to the outside world over HTTP.

When a user performs an action, the browser sends an HTTP request. The  API layer receives the request, validates its external data shape, calls the appropriate application use case, and converts the result into an HTTP response.
```mermaid
usecase-beta
direction LR
actor User("User")
systemBoundary "API Layer"
  RenameManuscript("Rename Manuscript")
end
User --HTTP Request--> RenameManuscript
RenameManuscript --"HTTP Response (JSON, status code)"--> User

```

**What it does**

- **Routes the request.** Each URL and method (like `PATCH /manuscripts/123/title`) maps to one function.
- **Checks the user is logged in.** This is what `@login_required` does.
- **Checks the shape of the data.** Is `title` a string? Is it 1 to 256 characters? Pydantic does this.
- **Calls the service** and its function with the checked data.
- **Builds the response.** It picks a status code (`204`, `404`, `400`) and the JSON to send back.

**What it does not do**

- It does not decide whether a title is *allowed* by the business rules. That is the domain's job.

**Shape vs. meaning**

| Shape                                                                                                                          | Meaning                                                                                                                                                       |     |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| Describes what information an object contains and how that information is structured. Example: "Is this a string?" (API layer) | Describe what an object is allowed to do, what conditions must hold, and what must never happen. Example: "Can a manuscript heading be blank?" (domain layer) |     |

```python
@manuscript_bp.patch("/<manuscript_id>/title")
@login_required
def rename_manuscript(project_id, manuscript_id):
    body = RenameManuscriptRequest.model_validate(request.get_json())
    container.manuscript.rename.execute(manuscript_id=manuscript_id, new_title=body.title)
    return "", 204
```

### Application layer (services)

**Job:** run one task (a "use case") from start to finish.

Think of it as a checklist. It does not know the rules. It only knows the order of steps. Each use case gets its own class, like `RenameManuscriptService` or `AppendSectionService`.

```mermaid
usecase-beta
direction LR
systemBoundary "API Layer"
  RenameManuscript("Rename Manuscript")
end
systemBoundary "Application Layer"
  RenameManuscriptService("Rename Manuscript Service")
end
RenameManuscript --Data Transfer Object--> RenameManuscriptService
RenameManuscriptService --Data Transfer Object--> RenameManuscript
```

**The usual steps**

1. Receive the data from the API (plain strings, or a DTO).
2. Turn the strings into value objects (`ManuscriptId`, `ManuscriptTitle`). Invalid data is rejected here.
3. Load the aggregate from the repository.
4. Call a method on it (`manuscript.rename(...)`).
5. Save it back through the repository.
6. Publish events if something happened.
7. Return a DTO or nothing.

> A **dataclass** is a Python class designed primarily to store and group related data. It automatically generates common methods, such as __init__() and __repr__(), reducing repetitive code. Use dataclasses for simple data structures, DTOs, and configuration objects. Avoid them when a class requires complex behavior or business logic. 
```python
class Student:
	def __init__(self, name: str, age: int):
		self.name = name
		self.age = age
		
student = Student(name="Alice", age=19)

print(student.name) # Alice
print(student.age) # 19
```
```python
from dataclasses import dataclass

@dataclass
class Student:
	name: str
	age: int

student = Student(name="Alice", age=19)

print(student.name) # Alice
print(student.age) # 19
```
Instead of manually writing repetitive initialization and comparison methods, Python generates them for you.

**A DTO** (Data Transfer Object) is a plain container of simple values. It carries data between layers.

```python
@dataclass
class RenameManuscriptDTO:
	id: str
	new_title: str
```

**Important rule:** domain objects like `Manuscript` stay inside this layer and below. The API only gets DTOs or nothing.

```python
class RenameManuscriptService:
    def execute(self, data: RenameManuscriptDTO) -> None:
        valid_id = ManuscriptId.from_str(data.id)
        valid_title = ManuscriptTitle(data.new_title)
        manuscript = self._repository.get_by_id(valid_id)
        if manuscript is not None:
            manuscript.rename(valid_title)
            self._repository.save(manuscript)
```

Notice there is no `if title is too long` here. That rule lives in `ManuscriptTitle`.

### Domain layer

**Job:** hold the business rules. This is the heart of the app.

It answers one question: "What is allowed?" It is plain Python. It does not know about Flask, databases, or HTTP. You could run it in a Python shell with nothing installed.

**What lives here**

- **Aggregates and entities** are objects with an identity and behavior. Two manuscripts with the same title are still different manuscripts, because their IDs differ. Examples: `Manuscript`, `Project`, `User`.
- **Value objects** are small, validated values. They have no identity. Two `Email("a@b.com")` objects are the same thing. Examples: `ManuscriptTitle`, `Heading`, `Email`.
- **Domain events** are facts that already happened, like `ManuscriptSaved`. Other parts of the app can react to them.
- **Domain errors** are broken rules, like `InvalidHeadingError`.

**Why value objects?**

They make it impossible to hold a bad value. If you have a `ManuscriptTitle`, it is already valid. You never need to check it again.

```python
@dataclass
class ManuscriptTitle:
    value: str

    def __post_init__(self):
        if not self.value.strip():
            raise InvalidHeadingError("Heading must not be blank.")
```

**What it must not do**

- Import Flask, SQL, Argon2, or any adapter.
- Know that services, routes, or databases exist.

### Infrastructure layer

**Job:** do the real, technical work with real tools.

The other layers say what they need. This layer provides it. Examples: storing data, hashing passwords, running a job queue.

```mermaid
usecase-beta
systemBoundary "Service Layer" 
	 service("Service")
	 port("Port")
end
systemBoundary "Infrastructure Layer" 
	 adapter("Adapter")
end
service --> port 
adapter --> port
```

**What it does**

- **Adapters** are the real classes that fit the port interfaces. `InMemoryManuscriptRepository` stores manuscripts in a list. `ArgonPasswordHasher` hashes passwords with Argon2.
- It takes a domain object and stores its data.
- It loads the data and rebuilds the domain object using the domain's own constructors, so the rules still apply.
- It returns **domain objects** to the application layer. It never returns raw database rows or dicts.

**What it does not do**

- Make business decisions. It stores and fetches. That's all.

**Why this is useful**

Today you store manuscripts in memory. Later you can write `SqlManuscriptRepository`. The services and domain do not change at all.

### Ports

**Job:** describe what the application needs, without saying how it's done.

A port is an abstract class with method names and no real code. It's a contract.

```mermaid
flowchart TD
    subgraph SERVICE["Service Layer"]
        service["CreateManuscriptService"]
        port(["ManuscriptRepository<br/>(Port)"])
        service --> port
    end

    subgraph INFRA["Infrastructure Layer"]
        in_memory["In-Memory Manuscript Repository<br/>(Adapter)"]
        mongo["MongoDB Manuscript Repository<br/>(Adapter)"]
    end

    in_memory -.->|implements| port
    mongo -.->|implements| port

    ram[("RAM")]
    mongod[("MongoDB")]

    in_memory --> ram
    mongo --> mongod
```

```python
class ManuscriptRepository(ABC):
    @abstractmethod
    def get_by_id(self, manuscript_id: ManuscriptId) -> Manuscript | None: ...

    @abstractmethod
    def save(self, manuscript: Manuscript) -> None: ...
```

- The service uses the port. It never knows which adapter is behind it.
- The adapter implements the port.
- Ports are written in domain words (`Manuscript`, `ManuscriptId`), not database words.
- Ports belong to the inner side (application/domain), not to infrastructure. This is what lets infrastructure depend on them, and not the other way around.

**Analogy:** a wall socket. Your laptop only needs the socket shape. It doesn't care which power plant is behind it.

### Composition root (`container.py`)

**Job:** connect everything at startup.

Services need adapters, but services must not import adapters. Someone has to plug them together. That is the container.

```python
manuscript_repo = InMemoryManuscriptRepository(...)   # create the adapter
build_manuscript_module(manuscript_repo, event_bus)   # plug it into the services
```

- It creates adapters.
- It gives them to the services.
- It is the **only** place that knows about both the services and the adapters.

To swap in-memory storage for a real database, you change this one file.

## The dependency rule

Imports point **inward**:

```
API  →  Application  →  Domain
Infrastructure  →  Application (ports)  →  Domain
```

- Domain imports nothing from the other layers.
- Application imports the domain and ports.
- API imports services and request models.
- Infrastructure imports ports and domain types.

If you ever see the domain importing Flask or a repository implementation, a rule has been broken.

## Quick summary

| Layer          | One-line job                     | Knows about   |
| -------------- | -------------------------------- | ------------- |
| API            | Translate HTTP to calls and back | Services      |
| Application    | Run the steps of one task        | Domain, ports |
| Domain         | Decide what's allowed            | Only itself   |
| Infrastructure | Do the real technical work       | Ports, domain |
| Ports          | Say what's needed                | Domain terms  |
| Container      | Plug it all together             | Everything    |

## Domain-Driven Design in Real Life.

**API layer = the cashier.**
Takes the customer's order and checks its shape ("one drink, size is small/medium/large"). Passes it on. Hands back the result.

**Application layer = the shift manager's routine for one task**, like "make an order."
Fetches the recipe card, tells the barista to follow it, files the receipt, rings the bell. Makes no recipe decisions itself.

**Domain layer = the recipe rules.**
"An espresso needs 18g of coffee. Never serve milk above 70°C." Pure knowledge, with no idea of cashiers, fridges, or suppliers.

**Infrastructure layer = the equipment and suppliers.**
Fridge, espresso machine, bean delivery. It does what it's told.

## Ports and adapters

- **Ports** = the labeled slots the manager relies on: "milk supply," "receipt printer." The manager only knows the label, not the brand.
- **Adapters** = the actual brand plugged into the slot (Brand X fridge, Brand Y printer).

## The dependency rule

```
Cashier → Manager → Recipe rules
Equipment → Manager (via labeled slots) → Recipe rules
```

- Recipe rules never mention cashiers or equipment.
- The manager knows the recipe rules and slot labels, never the brands.
- The cashier talks to the manager only.
- Equipment fits the slot labels and uses the recipe's terms ("espresso," "milk").

## Mapping to code

| Coffee shop | Code |
|---|---|
| Cashier | Flask routes + Pydantic request models |
| Shift manager's routine | `RenameManuscriptService` (one class per use case) |
| Recipe rules | `Manuscript`, `ManuscriptTitle`, `Heading` |
| Equipment | `InMemoryManuscriptRepository`, `ArgonPasswordHasher` |
| Labeled slots | `ManuscriptRepository`, `PasswordHasher` (ABCs) |

## Do and don't

**Do**
- Validate shape in the API layer, rules in the domain.
- Keep services as thin orchestration: load, call domain, save, publish.
- Let adapters import ports and domain types.

**Don't**
- Put business rules in services or routes.
- Import Flask, SQL, or Argon2 in the domain.
- Let the domain or services import adapters.

## Swap test

Replace the fridge brand: nothing else changes.
Change the espresso rule: only the recipe layer changes.
