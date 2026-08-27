---
id: "README"
title: "Tom Melchionna"
status: "accepted"
version: "1.0.0"
---
# Tom Melchionna

**Forward-Deployed Engineering · Solutions Architecture · Enterprise Delivery**

I build at the boundary between customer environments and the systems that have to survive them.

My background spans telecom, NOC operations, UCaaS/CCaaS, enterprise implementation, and global Professional Services. This public portfolio extends that field experience into APIs, reliability engineering, protocol evolution, incident intelligence, dependency risk, data systems, and applied AI.

> **Current portfolio status:** Public architecture and active implementation. Each repository publishes its architecture, implementation status, CI workflow, automated dependency updates, CodeQL analysis, testing strategy, and responsible-disclosure policy. The current acceptance target is tested, end-to-end vertical slices per repository.

---

## Current Engineering Portfolio

| Project | Problem | Primary Stack | Verification & Status |
|---|---|---|---|
| [**Break Detector**](https://github.com/tm3l/tm3l-break-detector) | Detect incompatible OpenAPI changes before deployment | Rust · Go · TypeScript · OpenAPI · PostgreSQL · SSE | [![CI](https://github.com/tm3l/tm3l-break-detector/actions/workflows/ci.yml/badge.svg)](https://github.com/tm3l/tm3l-break-detector/actions/workflows/ci.yml) [![CodeQL](https://github.com/tm3l/tm3l-break-detector/actions/workflows/codeql.yml/badge.svg)](https://github.com/tm3l/tm3l-break-detector/actions/workflows/codeql.yml)<br/>*Rust AST engine + Go SSE server + React 19 viewer* |
| [**Postmortem Machine**](https://github.com/tm3l/tm3l-postmortem-machine) | Extract recurring failure patterns from incident reports | Python 3.12 · Go · TypeScript · PostgreSQL · pgvector | [![CI](https://github.com/tm3l/tm3l-postmortem-machine/actions/workflows/ci.yml/badge.svg)](https://github.com/tm3l/tm3l-postmortem-machine/actions/workflows/ci.yml) [![CodeQL](https://github.com/tm3l/tm3l-postmortem-machine/actions/workflows/codeql.yml/badge.svg)](https://github.com/tm3l/tm3l-postmortem-machine/actions/workflows/codeql.yml)<br/>*Python NLP classifier + Go API + React 19 explorer* |
| [**Protocol Time Machine**](https://github.com/tm3l/tm3l-protocol-time-machine) | Model how Internet standards update, obsolete, and reference one another | Go 1.23 · TypeScript · D3.js · PostgreSQL · Docker | [![CI](https://github.com/tm3l/tm3l-protocol-time-machine/actions/workflows/ci.yml/badge.svg)](https://github.com/tm3l/tm3l-protocol-time-machine/actions/workflows/ci.yml) [![CodeQL](https://github.com/tm3l/tm3l-protocol-time-machine/actions/workflows/codeql.yml/badge.svg)](https://github.com/tm3l/tm3l-protocol-time-machine/actions/workflows/codeql.yml)<br/>*RFC graph lineage ingestion + visual timeline playback* |
| [**Dep Radar**](https://github.com/tm3l/tm3l-dep-radar) | Trace dependency and vulnerability blast radius from SBOMs and lockfiles | Go 1.23 · TypeScript · PostgreSQL · CycloneDX · SPDX | [![CI](https://github.com/tm3l/tm3l-dep-radar/actions/workflows/ci.yml/badge.svg)](https://github.com/tm3l/tm3l-dep-radar/actions/workflows/ci.yml) [![CodeQL](https://github.com/tm3l/tm3l-dep-radar/actions/workflows/codeql.yml/badge.svg)](https://github.com/tm3l/tm3l-dep-radar/actions/workflows/codeql.yml)<br/>*Recursive CTE blast radius engine + interactive DAG viewer* |

---

## Automated Fleet Compliance & Quality Scorecard

Every repository in this showcase is continuously audited by an automated compliance engine evaluating 10 engineering standards across security, CI/CD, supply chain, and data integrity:

| Standard | Domain | Verification Mechanism | Status |
|---|---|---|---|
| **STD-001: Zero-Trust Secrets** | Security | OS credential helper authentication & clean remotes | ✅ **Pass** |
| **STD-002: Multi-Language CI** | Build / CI | Polyglot GitHub Actions matrix on LTS runtimes (Go, Rust, Python, Node) | ✅ **Pass** |
| **STD-003: Deterministic Supply Chain** | Supply Chain | Committed lockfiles (`npm ci`, `Cargo.lock`, `go.sum`) & Dependabot | ✅ **Pass** |
| **STD-004: Two-Way Migrations** | Database | Symmetrical `.up.sql` / `.down.sql` schema pairs with rollback verification | ✅ **Pass** |
| **STD-005: Local-First Runnables** | DevEx | Standardized `Makefile` targets (`build`, `test`, `lint`, `run`, `smoke`) | ✅ **Pass** |
| **STD-006: Observable Contracts** | Observability | Unauthenticated `/healthz` endpoints & structured JSON telemetry | ✅ **Pass** |
| **STD-007: Continuous Security** | Security | Scheduled CodeQL static analysis & committed `SECURITY.md` policies | ✅ **Pass** |
| **STD-008: Three-Tier API Contracts** | API Architecture | OpenAPI 3.1 specifications & git-native Bruno (`.bru`) smoke suites | ✅ **Pass** |
| **STD-009: ADR Decision Lifecycle** | Governance | Formal context, consequence, and alternative decision records | ✅ **Pass** |
| **STD-010: Reliability Postmortems** | Reliability | Blameless incident analysis & root-cause failure taxonomy | ✅ **Pass** |

> **Fleet Compliance Rating:** 🏆 **Platinum Tier (1150 / 1150 pts · 100%)** verified across all repositories.

---

## How I Work

**Understand → Engineer → Ship → Improve**

- **Understand** the customer environment, operating constraints, and actual failure modes.
- **Engineer** explicit contracts, bounded interfaces, and observable system behavior.
- **Ship** the smallest complete and testable vertical slice.
- **Improve** the system by converting field evidence into reusable tooling, documentation, and controls.

---

## Engineering Principles

- **Contracts before integration assumptions**: OpenAPI schemas and plain-text test suites define boundaries before code is written.
- **Failure paths are part of the design**: Graceful degradation, circuit breakers, and two-way rollback migrations are mandatory.
- **Tests and evidence outrank architecture claims**: Multi-language CI matrices and static CodeQL scans gate every change.
- **Status, limitations, and unresolved decisions remain explicit**: Clear ADRs/PDRs document why decisions were made and their trade-offs.
- **Zero-trust credential hygiene**: Authentication relies on system credential helpers and ephemeral secrets; zero credentials on disk.
- **The handoff is part of the implementation**: Standardized Makefiles, health probes (`/healthz`), and reproducible container fixtures ensure anyone can run the systems locally.

---

## Current Technical Focus

**Languages:** Go · Python · Rust · TypeScript · SQL · Bash

**APIs and Data:** REST · OpenAPI · JSON · YAML · TOML · PostgreSQL · SQLite · pgvector · DuckDB

**Platform & Security:** Linux · Docker · Podman · Kubernetes/K3s · Git · GitHub Actions · CodeQL · Dependabot · Bruno · Cloudflare

**Applied AI:** LLM integration · RAG · embeddings · model routing · local inference · agent workflows · evaluation · observability

**Production Systems:** SIP · VoIP · UCaaS/CCaaS · MPLS · contact centers · incident response · QA/UAT · cutover · hypercare

---

## Background

I spent more than 15 years moving from Tier 2 support and NOC operations through complex voice, data, and contact-center implementation into global Professional Services leadership.

That experience shaped how I approach engineering today: understand the real environment, make dependencies visible, design for failure, establish clear ownership, and leave behind a system another team can operate.

---

## Elsewhere

- **Portfolio:** [tmel.tm3l.com](https://tmel.tm3l.com)
- **LinkedIn:** [linkedin.com/in/tommelchionna](https://www.linkedin.com/in/tommelchionna)
- **Email:** [tmelchionna@gmail.com](mailto:tmelchionna@gmail.com)
