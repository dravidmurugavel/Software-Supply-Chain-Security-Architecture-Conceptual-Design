# Software Supply-Chain Security Architecture (Conceptual Design)

A five layer architecture for enterprise software supply chain security, built around OWASP Dependency-Track v5.2.3 and a contextual integration framework that decides what actually gets fixed first.

**Status: conceptual design.** No implementation, no deployment, no measured results. Everything here is a proposal. Tool capabilities are checked against vendor documentation and cited. Design decisions are mine and are arguable.

| | |
|---|---|
| Author | Dravid Prasad M |
| Registration | RPGCSE 2552 |
| Programme | Post Graduate Diploma in Cybersecurity Technology, 2026-2027 |
| Institution | Institute of Good Manufacturing Practices India (IGMPI), Centre for Cyber Forensics and Cyber Security, C-6 Qutab Institutional Area, New Delhi 110016 |
| Submitted | December 2026 |

---

## The problem in one paragraph

A CVSS 9.8 in a library that never ships to production is not an emergency. A CVSS 5.3 in a library behind an unauthenticated public endpoint is. Severity scores describe how bad a flaw could be if someone worked out how to use it. They say nothing about whether the affected code is deployed, reachable, exposed, or owned by anyone who can fix it. Enterprise triage queues collapse when those two questions get answered by the same number.

This design keeps Dependency-Track as the system of record for components and vulnerability intelligence, and puts a separate correlation and risk layer beside it that joins that inventory to deployment reality before anything becomes a ticket.

---

## Architecture

![Software supply chain security architecture](assets/architecture-diagram.png)

Five colour coded layers. Evidence from development, inventory and production flows into the contextual integration framework, which splits findings into critical/high and medium/low. Remediation runs back through CI/CD, redeployment and verification, and writes VEX and analysis history back into Dependency-Track. A reading guide for the diagram is in [docs/README.md](docs/README.md).

| Layer | Role | Primary tools | Writeup |
|---|---|---|---|
| 1 | Development and CI/CD | Jenkins, Syft, SAST/SCA, Cosign, SLSA | [docs/02](docs/02-layer-1-development-and-cicd.md) |
| 2 | Component inventory and vulnerability intelligence | Dependency-Track v5.2.3 | [docs/03](docs/03-layer-2-dependency-track.md) |
| 3 | Production visibility | Kubernetes API, runtime telemetry, CMDB | [docs/04](docs/04-layer-3-production-visibility.md) |
| 4 | Contextual integration framework | Adapter, correlation engine, risk engine | [docs/05](docs/05-layer-4-contextual-integration-framework.md) |
| 5 | Remediation workflow | Jira or ServiceNow, Renovate or Dependabot | [docs/06](docs/06-layer-5-remediation-workflow.md) |

Layer 4 is the contribution. Layers 1, 2, 3 and 5 integrate tools that already exist and already work. The claim is not that those tools are insufficient at their jobs. The claim is that the joins between them are where enterprise remediation decisions actually get made, and today those joins are a person with four browser tabs.

---

## Research contributions

1. **Layered security architecture.** An end to end design connecting development, inventory, production visibility, contextual intelligence and remediation.
2. **Contextual integration framework.** One framework correlating reachability, provenance, runtime exposure and ownership into a single risk view.
3. **Multi-dimensional prioritization.** CVSS, EPSS, KEV and environmental context combined in one reproducible model.
4. **Automated remediation workflow.** Vulnerability management connected to enterprise ticketing and dependency update tooling, with verification of the deployed fix.
5. **Qualitative comparative analysis.** The design assessed against existing tools and frameworks on scope and fit.

---

## Layout

```
.
├── README.md
├── references.md
├── assets/
│   └── architecture-diagram.png
├── architecture/
│   ├── evidence-contract.md
│   └── decision-records.md
└── docs/
    ├── README.md
    ├── 01-problem-and-threat-model.md
    ├── 02-layer-1-development-and-cicd.md
    ├── 03-layer-2-dependency-track.md
    ├── 04-layer-3-production-visibility.md
    ├── 05-layer-4-contextual-integration-framework.md
    ├── 06-layer-5-remediation-workflow.md
    ├── 07-risk-model.md
    ├── 08-comparative-analysis.md
    ├── 09-enterprise-adoption.md
    └── 10-limitations-and-validation.md
```

---

## Reading order

**Reviewing the design:** [01 problem and threat model](docs/01-problem-and-threat-model.md), then [05 the framework](docs/05-layer-4-contextual-integration-framework.md), then [07 risk model](docs/07-risk-model.md). Those three carry the argument.

**Implementing it:** [evidence contract](architecture/evidence-contract.md) first, because every layer boundary is that schema. Then the layer files in order. Then [09 adoption](docs/09-enterprise-adoption.md).

**Assessing the academic claim:** [10 limitations and validation](docs/10-limitations-and-validation.md) and [08 comparative analysis](docs/08-comparative-analysis.md). Neither contains measurements, because none exist.

---

## What this repository does not claim

- No prototype was built. Every tool table is labelled proposed design or planned prototype.
- No performance improvement is claimed. Not faster triage, not fewer false positives, not lower MTTR. Those are what a prototype would measure.
- The risk weights and thresholds are a starting proposal, not a calibrated model. [07](docs/07-risk-model.md) states what would calibrate them.
- Reachability analysis is consumed from SAST/SCA tooling. That assumption is the largest single dependency in the design and the hardest to validate.

---

## Why the version pin matters

The platform you trust to assess your supply chain is itself software in your supply chain. Dependency-Track versions 5.0.0 through 5.2.2 accepted an OIDC access token issued to a different application and logged the caller in as that user, with that user's teams and permissions. Fixed in 5.2.3 and 4.14.8 ([GHSA-58v4-33qg-wxj8](https://offensive360.com/discoveries/ghsa-58v4-33qg-wxj8-dependency-track-oidc-login/)). Pinning v5.2.3 is the difference between an inventory platform and an authenticated bypass into your entire component portfolio.

---

## Credit and licence

Copyright 2026 Dravid Prasad M. Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

The licence covers the design text, documentation and architecture diagram in this repository. It does not cover the referenced tools, which carry their own licences, or the cited literature, which remains the work of its authors. Tooling credit to the OWASP Foundation for Dependency-Track and CycloneDX, and to Anchore for Syft. Sources are listed in [references.md](references.md).
