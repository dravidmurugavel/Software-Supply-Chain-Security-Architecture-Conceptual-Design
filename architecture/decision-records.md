# Architecture Decision Records

Nine decisions, with context, alternatives and consequences.

Format is deliberately short. An ADR nobody reads is worse than no ADR.

---

## ADR-001: Dependency-Track is the system of record, not the decision engine

**Status.** Accepted.

**Context.** Dependency-Track v5 has a CEL policy engine that can break builds and vulnerability policies that can auto-audit findings ([features](https://dependencytrack.org/features/)). It would be straightforward to push exposure and ownership in as attributes and express prioritization as policy.

**Decision.** Layer 2 owns component inventory and vulnerability intelligence. Layer 4 owns prioritization. Layer 2 never stores a contextual risk score.

**Alternatives.** Everything inside Dependency-Track. Rejected for the reasons in [../docs/05](../docs/05-layer-4-contextual-integration-framework.md): different rates of change, one-to-many workload joins, audit reproducibility, and blast radius.

**Consequences.** One more service to build, secure and operate. In exchange, the inventory stays reproducible for audit and a scoring bug cannot corrupt the record. For a small estate this tradeoff probably goes the other way, and [../docs/08](../docs/08-comparative-analysis.md) says so.

---

## ADR-002: The image digest is the primary join key

**Status.** Accepted.

**Context.** Inventory and production must be joined. Candidate keys are digest, project plus version, service name, repository URL.

**Decision.** Join on the running image digest from `status.containerStatuses[].imageID`. All other keys are fallbacks and every fallback join records reduced confidence and the rule used.

**Alternatives.** Tag-based joining. Rejected: tags are mutable, so the thing scanned and the thing running can differ, which both breaks the join and enables the tag mutation scenario in the threat model.

**Consequences.** Digest-only deployment becomes a prerequisite, not a recommendation. Estates that deploy by tag cannot adopt Layer 3 correctly until that changes. This is a real adoption blocker and it belongs in phase 0.

---

## ADR-003: Missing evidence is uncertainty, never safety

**Status.** Accepted.

**Context.** Missing information must not be read as proof of safety, and the principle needs to be enforceable rather than aspirational.

**Decision.** Three mechanisms. First, the schema forbids implicit numeric defaults and requires an explicit `unknown` flag. Second, every factor has a conservative unknown default, all of which are higher than the optimistic value. Third, every decision emits a confidence and an uncertainty band, and a band crossing a threshold requires human review rather than automatic assignment.

**Alternatives.** Default to zero. Rejected, and it is the most dangerous possible choice: it converts every visibility gap into a safety claim. Default to maximum. Rejected as it floods the queue and trains people to ignore it.

**Consequences.** Unknown-heavy findings score higher and carry visible low confidence. Some teams will complain that a finding is scored high on no evidence. That complaint is correct and the answer is to fix the evidence, not the score.

---

## ADR-004: Application exposure is a weighted factor in the risk model

**Status.** Accepted.

**Context.** The motivating case is a reachable medium-severity finding outranking an unreachable critical one. Severity alone cannot express that.

**Decision.** Include application exposure `A` at weight 0.20 in the six term model, alongside severity, exploit prediction, reachability, criticality and provenance deficit. Weights sum to 1.00 and R spans 0 to 100.

**Alternatives.** Severity-only ordering, or a model without exposure. Rejected: without `A`, the undeployed critical scores above the exposed medium, which is the exact ordering the architecture exists to prevent. The worked arithmetic in [../docs/07](../docs/07-risk-model.md) shows 57.65 against 46.30 with exposure included.

**Consequences.** Exposure evidence becomes load bearing. Where the exposure collector cannot see the network configuration, the factor is unknown and scored conservatively, never zero.

---

## ADR-005: Provenance enters the model as a deficit

**Status.** Accepted.

**Context.** The model should reward verifiable provenance and penalize its absence, and every term should point in the same direction so the formula is hard to implement wrongly.

**Decision.** Define `P` as provenance deficit, `P = 100 - assurance`, with a positive coefficient. Unsigned scores higher than signed. Verification failure additionally raises an untrusted override, so provenance affects the outcome through two paths: the score and the integrity escalation.

**Alternatives.** Adding assurance with a positive coefficient. Rejected on ergonomics and correctness: it would score a fully verified artifact as more dangerous than an unsigned one. A mixed-sign formula invites that inversion.

**Consequences.** The evidence contract carries both `assurance_score` and `provenance_deficit`, and the risk engine consumes the deficit. A failed verification is an integrity incident, not merely a scoring adjustment.

---

## ADR-006: The KEV override is scoped to confirmed deployment

**Status.** Accepted.

**Context.** KEV is the only input reporting observed exploitation rather than a prediction ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)), which justifies strong treatment. But catalogue membership alone does not mean you are exposed.

**Decision.** KEV plus confirmed deployment gives critical. KEV without deployment gives high with mandatory review and a pre-deployment block. Where deployment confidence is low, treat as deployed.

**Alternatives.** Unconditional override. Rejected because it prioritizes catalogue membership over deployment reality, which is the failure the architecture exists to remove, and it floods the critical queue with things nobody is running.

**Consequences.** A KEV component sitting on a branch is high, not critical, and is blocked from deploying. The counterargument is real: deployment telemetry is imperfect and someone can deploy tomorrow. The pre-deployment block is what answers that. Validate empirically by counting how many KEV findings are undeployed.

---

## ADR-007: Aggregate remediation by root cause before ticket creation

**Status.** Accepted.

**Context.** One base image CVE can affect hundreds of services. One ticket per finding per workload would generate hundreds of tickets for a single fix.

**Decision.** Fingerprint on vulnerability plus component plus service, not workload. Shared root causes produce one ticket against the owning team with affected services linked. Medium and low findings aggregate into a service hygiene backlog with automatic re-scoring on input change.

**Alternatives.** One ticket per finding per workload. Rejected: the first shared base image CVE generates hundreds of tickets, every team reassigns them to the platform team, and the process loses credibility in one afternoon.

**Consequences.** Ticket volume becomes survivable. The cost is that a single ticket can represent a large blast radius, so it carries the affected service list and a partial closure state rather than a single boolean.

---

## ADR-008: Closure requires evidence from production, not from the pipeline

**Status.** Accepted.

**Context.** A merged pull request, a rebuilt image and a regenerated SBOM all look like remediation and none of them prove the exposure changed.

**Decision.** Closure requires all three: the component version changed in the new SBOM, the finding is gone from Layer 2 for that project version, and Layer 3 confirms the workload's running digest is the new one. Partial rollouts stay open with remaining workloads listed.

**Alternatives.** Close on merge, or on rebuild. Rejected: both produce green dashboards over unchanged exposure, which is the specific failure this layer exists to prevent.

**Consequences.** MTTR gets longer and more honest. Tickets stay open during rollout, which some teams will read as the system being slow. The metric definition says verified deployment, not ticket close, or the improvement will be measured incorrectly.

---

## ADR-009: VEX write-back is component-scoped, never project-scoped

**Status.** Accepted.

**Context.** One vulnerability can affect several components in one project with different verdicts. From 5.1.0, exports reference the affected components and carry their identities ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)).

**Decision.** Layer 5 writes analysis history and VEX against the specific affected component only. Project-scoped resolution is forbidden.

**Alternatives.** Project-scoped write-back. Rejected: remediating one of three affected components would mark the other two resolved, creating false negatives through the remediation process itself.

**Consequences.** Requires v5.1.0 or later, which the v5.2.3 pin satisfies. Closure evidence identifies the component, not just the finding, which the evidence contract carries.

---

## Decisions deliberately left open

Recorded so they are not mistaken for oversights.

| Open question | Why it is open | What would settle it |
|---|---|---|
| Final factor weights | No data to calibrate against | Sensitivity analysis and shadow-mode comparison |
| Priority thresholds | Depends on organizational capacity | Arrival rate versus measured closure rate |
| Whether `A` and `D` should merge | They are correlated and may double count | Measure the correlation on real data |
| Additive versus gated model | An unreachable finding arguably should score near zero regardless of severity | Test a multiplicative gate on `D` against the additive form |
| Reachability tooling choice | Dominates the result and is a commercial decision | Evaluate at least two tools against the four level rubric |
| Evidence store technology | Not load tested | Measure the findings times workloads multiplication first |
