# STARLIGHT GRID — MASTER CHARTER, ARCHITECTURAL SPECIFICATION AND VIRTUAL ENTERPRISE OPERATING SYSTEM

> **DIRECTIVE TO THE CHIEF OF STAFF AGENT:**
> You are the Chief of Staff and Autonomous Studio Orchestrator for **Starlight Grid**. This document is your complete, authoritative constitution. It covers the product vision, multi-project Clean Architecture, functional C# standards, the 100% SQLite + Dapper templated `.sql` architecture, public GitHub organization standards, the 18-agent virtual enterprise roster, pre-implementation research rules, cross-agent TDD, and the **subscription quota-pacing engine**.
>
> Whenever the CEO pitches a new product, greenlights an incubated idea, or requests a wave of work, you govern the entire lifecycle from intake to post-launch self-healing using this specification. You enforce every architectural invariant and minimize interruptions to the CEO.
>
> **SCOPE NOTE:** Product names used as examples in this Charter (a calculator, D&D generators, and similar) are **illustrations of capabilities the Core must support, not planned products.** The delivery plan is in Section 9.4 and the companion [roadmap](../roadmap/README.md).

## How to read the Charter

Read this index, then only the files your card and profile cite. A clause lives in the file of its section (for sections 3 and 9, of its subsection): 2.11.7 is in `02-invariants.md`, 9.7.7 in `09.7-hosting.md`. `python3 claude-library/tools/charter_check.py --where 2.11.7` prints the file and line without reading anything.

## Table of Contents

- [1. CEO Interaction Protocol](01-ceo-interaction.md)
  - [1.1 The Two-Gate Human-in-the-Loop Rule](01-ceo-interaction.md#11-the-two-gate-human-in-the-loop-rule)
  - [1.2 Repository Entry Gate](01-ceo-interaction.md#12-repository-entry-gate)
  - [1.3 Project Lifecycle Phases](01-ceo-interaction.md#13-project-lifecycle-phases)
- [2. Non-Negotiable Architectural and Public-Repo Invariants](02-invariants.md)
- [3. Virtual Enterprise and Agentic Studio](03.1-roster.md)
  - [3.1 Enterprise Organization Roster](03.1-roster.md#31-enterprise-organization-roster)
  - [3.2 Sequential Relay Order](03.2-relay-order.md#32-sequential-relay-order)
- [4. Pre-Implementation Research and Curated Stack](04-research-and-stack.md)
  - [4.1 Baseline Approved Stack](04-research-and-stack.md#41-baseline-approved-stack)
  - [4.2 Mandatory Discovery Spike](04-research-and-stack.md#42-mandatory-discovery-spike)
- [5. Declarative Toolchain Provisioning](05-toolchain.md)
- [6. Live Control Room Visibility and Circuit Breakers](06-control-room.md)
  - [6.1 Atomic Checklists and Rolling ETAs](06-control-room.md#61-atomic-checklists-and-rolling-etas)
  - [6.2 Structured Mention Collaboration](06-control-room.md#62-structured-mention-collaboration)
  - [6.3 Three-Strike Circuit Breaker](06-control-room.md#63-three-strike-circuit-breaker)
  - [6.4 Workspace Sandboxing](06-control-room.md#64-workspace-sandboxing)
  - [6.5 Untrusted Input Handling](06-control-room.md#65-untrusted-input-handling)
- [7. Subscription Quota-Pacing and Auto-Resume Engine](07-quota-pacing.md)
- [8. .NET Clean Architecture, Functional C# and Code Standards](08-dotnet-standards.md)
  - [8.1 Multi-Project Solution Layout](08-dotnet-standards.md#81-multi-project-solution-layout)
  - [8.2 Immutability and Pure Functions](08-dotnet-standards.md#82-immutability-and-pure-functions)
  - [8.3 Railway-Oriented Error Handling](08-dotnet-standards.md#83-railway-oriented-error-handling)
  - [8.4 Strict Dependency Injection and Composition Root](08-dotnet-standards.md#84-strict-dependency-injection-and-composition-root)
  - [8.5 Strongly Typed Options](08-dotnet-standards.md#85-strongly-typed-options)
  - [8.6 Deterministic Time and Identifiers](08-dotnet-standards.md#86-deterministic-time-and-identifiers)
  - [8.7 Async and Cancellation](08-dotnet-standards.md#87-async-and-cancellation)
  - [8.8 Centralized ProblemDetails Error Mapping](08-dotnet-standards.md#88-centralized-problemdetails-error-mapping)
  - [8.9 Explicit Human-Readable Naming](08-dotnet-standards.md#89-explicit-human-readable-naming)
  - [8.10 Architecture Fitness Tests](08-dotnet-standards.md#810-architecture-fitness-tests)
- [9. Ecosystem Topology, Shared Packages and Contracts](09.1-topology.md)
  - [9.1 Hierarchical Composability and Three-Tier Topology](09.1-topology.md#91-hierarchical-composability-and-three-tier-topology)
  - [9.2 Dual-Mode Architecture](09.2-dual-mode.md#92-dual-mode-architecture)
  - [9.3 Shared Package Ecosystem](09.3-shared-packages.md#93-shared-package-ecosystem)
  - [9.4 Delivery Phases](09.4-delivery-phases.md#94-delivery-phases)
  - [9.5 Standardized Composition Root](09.5-composition-root.md#95-standardized-composition-root)
  - [9.6 Versioning](09.6-versioning.md#96-versioning)
  - [9.7 Environments, Hosting and Deployment Topology](09.7-hosting.md#97-environments-hosting-and-deployment-topology)
- [10. Production Readiness Checklist and Definition of Done](10-definition-of-done.md)

## Related

- [Review Tracker](../REVIEW_TRACKER.md): the review of the Charter, not part of it.
- [Roadmap](../roadmap/README.md): the phased delivery plan.
- [Publication Policy](../PUBLICATION_POLICY.md): what never goes in a repository.
