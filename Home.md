# Theseus Wiki

A thesis writing workspace with sources, revisions, and an AI assistant.

Repository: [Theseus on GitHub](https://github.com/OWNER/theseus)

## Development Workflow

- [AI-Assisted Workflow](AI‐Assisted-Workflow) — Spec-driven development: requirements, design, tasks, implementation, and verification. Includes developer guidelines for working with Kiro.

## Architecture

- [Layered Architecture](Layered-Architecture) — API, application, domain, and infrastructure layers, and the dependency rule that keeps them separate.
- [Ports and Adapters](Ports-and-Adapters) — How the domain defines what it needs (ports) and infrastructure provides how (adapters).

## Domain-Driven Design

- [Domain Models](Domain-Models) — Aggregates, entities, and value objects: the building blocks of the domain layer.
- [Bounded Contexts](Contexts) — How contexts stay independent, communicate through events, and relate via context mapping patterns.
- [Domain Events](Domain-Events) — Recording what happened in the domain, and how handlers react through the in-process event bus.

## Asynchronous Processing

- [Queue-Worker Architecture](Queue‐Worker-Architecture) — Decoupling slow indexing work behind a job queue and a worker.
