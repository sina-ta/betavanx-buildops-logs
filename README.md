# BetavanX BuildOps — Architecture Log Repository

This repository stores the **architectural lineage** of BetavanX BuildOps — separate from source code, runtime files, and implementation binaries.

## Purpose

This repository is historical memory and governance continuity for:

- BetavanX BuildOps architecture evolution
- Canonical authority hardening history
- Operational modeling evolution
- Migration and taxonomy normalization records
- Implementation governance alignment history
- ADR (Architecture Decision Record) history
- Session logs and phase completion records

## What BuildOps Is

BuildOps is modeled as a **Construction Execution Operating System** — not generic project management software, ERP abstraction, dashboard-centric workflow SaaS, or bookkeeping-first tooling.

Core architectural identity:

- Execution causality
- Contractor survivability
- Liquidity-aware execution
- Operational lineage and forensic reconstruction
- Inspection-driven structural authorization
- Reinforced concrete lifecycle modeling

## Repository Structure

```plaintext
betavanx-buildops-logs/
├── logs/
│   ├── sessions/        # Session completion logs
│   ├── architecture/    # Authority hardening & architecture phase logs
│   ├── migration/       # Repository migration & structure normalization
│   ├── implementation/  # Implementation alignment history
│   └── governance/      # Governance and terminology records
├── adr/                 # Architecture Decision Records (copies or references)
├── archive/             # Archived superseded log material
└── indexes/             # Master indexes (sessions, ADRs, phases)
```

## Primary Source Repository

Canonical architecture documents live in the main BuildOps documentation repository. This repository records **how and when** that architecture evolved — not the live authority documents themselves.

## Indexes

| Index | Path |
|---|---|
| Session Index | `indexes/SESSION-INDEX.md` |
| ADR Index | `indexes/ADR-INDEX.md` |
| Phase Index | `indexes/PHASE-INDEX.md` |

## Rules

- **Do** record architecture evolution, phase completion, and governance decisions here.
- **Do not** store source code, build artifacts, runtime binaries, or `.env` secrets.
- **Do not** mix implementation code into this repository.

This repository exists for **architecture lineage only**.
