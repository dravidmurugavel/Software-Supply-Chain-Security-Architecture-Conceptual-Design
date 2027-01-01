# Documentation

Ten documents. The five layer files are the architecture. The other five are the argument, the model, the comparison, the rollout and the limitations.

---

## Index

| File | The question it answers |
|---|---|
| [01-problem-and-threat-model.md](01-problem-and-threat-model.md) | What are we defending, against whom, and why does severity-only triage fail |
| [02-layer-1-development-and-cicd.md](02-layer-1-development-and-cicd.md) | How does trustworthy component and provenance evidence get produced |
| [03-layer-2-dependency-track.md](03-layer-2-dependency-track.md) | What is the system of record, and what does it deliberately not decide |
| [04-layer-3-production-visibility.md](04-layer-3-production-visibility.md) | Is this component deployed, exposed, owned and important |
| [05-layer-4-contextual-integration-framework.md](05-layer-4-contextual-integration-framework.md) | How does evidence from four sources become one defensible decision |
| [06-layer-5-remediation-workflow.md](06-layer-5-remediation-workflow.md) | How does a decision become a verified fix rather than a closed ticket |
| [07-risk-model.md](07-risk-model.md) | The formula, the scaling rubric, the thresholds, worked arithmetic |
| [08-comparative-analysis.md](08-comparative-analysis.md) | Why this and not an existing platform, assessed qualitatively |
| [09-enterprise-adoption.md](09-enterprise-adoption.md) | Phased rollout, ownership, failure modes, operating model |
| [10-limitations-and-validation.md](10-limitations-and-validation.md) | What is unproven and exactly how to prove or disprove it |

Supporting: [../architecture/evidence-contract.md](../architecture/evidence-contract.md) for the schema at every layer boundary, and [../architecture/decision-records.md](../architecture/decision-records.md) for the decisions behind the shape.

---

## The architecture

![Software supply chain security architecture](../assets/architecture-diagram.png)

### How to read the diagram

**Development and CI/CD.** Developer commits code, Jenkins runs the pipeline. Syft produces the CycloneDX SBOM. SAST/SCA reachability analysis runs in parallel. The build produces a container image published to the artifact registry. Cosign and SLSA verification attest and verify the artifact.

**OWASP Dependency-Track.** The SBOM enters through CycloneDX BOM ingestion and becomes the component inventory. From the inventory: vulnerability intelligence with CVSS, EPSS and KEV; the native CEL policy engine, which feeds gate decisions back to Jenkins; REST API and webhooks, which push evidence to the framework; and VEX / analysis history, which receives write-back from remediation.

**Production visibility.** Kubernetes deployment and runtime telemetry produce exposure and ownership. This flows to the framework, not into the inventory.

**Contextual integration framework.** The context integration adapter normalizes everything. Evidence correlation joins vulnerability to component to image to workload to team. The contextual risk engine scores, and the risk priority decision splits findings into critical/high and medium/low.

**Remediation workflow.** Critical/high findings become Jira or ServiceNow tickets. Renovate or Dependabot opens a pull request. CI/CD rebuilds and tests, producing a new SBOM and artifact that re-enters ingestion. The updated version deploys, remediation is verified, and the ticket and VEX are updated. The loop closes back into Jenkins and Dependency-Track.

Two things about the shape are deliberate.

Production visibility does not write to Dependency-Track. Production evidence and inventory evidence meet only inside the framework. If production could write to the inventory, a mislabelled deployment could silently rewrite component truth, and you would lose the ability to answer what is in the artifact independently of where it runs.

Remediation writes back to Dependency-Track, not to the framework. VEX and analysis history are durable records of a decision about a component. They belong in the system of record. The risk score is derived and disposable, recomputable from evidence at any time.

---

## Conventions used in these files

- **Proposed** means design intent with no implementation behind it.
- **Illustrative** on a command block means the syntax is correct to the best of my knowledge but was not executed against a live pipeline. Verify before use.
- Tool capability claims carry a link to vendor documentation. Literature is cited by author and year, full entries in [../references.md](../references.md).
- Every layer file ends with a handoff contract and a failure mode table, because those are the two sections an implementer actually needs.
