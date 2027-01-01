# Layer 4: Contextual Integration Framework

**Purpose.** Turn evidence from four sources into one defensible, reproducible, auditable prioritization decision.

**Status.** Proposed design. This is the core contribution of the work. Nothing here was implemented.

---

## 1. Why this layer exists rather than a feature request

The obvious objection to this entire design is: why not ask Dependency-Track to add these fields. It has an API, it has CEL policies, it has a database. Push exposure and ownership in as custom attributes and write a policy expression.

That is the right question and it deserves a real answer rather than a diagram.

| Reason | Argument |
|---|---|
| Different rate of change | Inventory changes on build. Deployment state changes on autoscale, rollout and failure. Writing the second into the first makes the record churn constantly |
| Different truth semantics | The inventory must be reproducible for audit. A risk score is a derived opinion that should be recomputable, not stored as fact |
| Many-to-many joins | One image runs in twelve workloads across three clusters with different exposure. A single custom field on a project cannot represent that without lying |
| Evidence provenance | A score must be explainable as "these six inputs, at these timestamps, with these confidences". That is a different data model from an inventory |
| Blast radius | A bug in scoring should not corrupt the system of record |

The counterargument, which is legitimate: a separate service is another thing to run, secure, monitor and staff. For a small organization, CEL policies over pushed attributes are probably the better engineering choice. This architecture is aimed at estates where the many-to-many join and the audit requirement are real. Saying that plainly is more useful than claiming it fits everyone.

---

## 2. Component 1: contextual integration adapter

**Job.** Normalize. Nothing else.

The adapter is a set of connectors, one per source, each producing records in the common schema defined in [../architecture/evidence-contract.md](../architecture/evidence-contract.md).

| Connector | Pulls | Mechanism |
|---|---|---|
| Layer 1 | Reachability findings, verification results, generator identity | Pipeline artifact or API callback |
| Layer 2 | Findings, CVSS, EPSS, KEV, VEX, analysis history | Webhooks for change, REST for reconciliation |
| Layer 3 | Workload observations, exposure, ownership, criticality, coverage | Collector push |
| CMDB | Authoritative ownership and criticality | Scheduled sync |

Adapter responsibilities, in priority order:

1. **Normalize identifiers.** purl, digest, project id, workload id into canonical form. Reject rather than guess when an identifier cannot be parsed.
2. **Timestamp everything.** Source timestamp and ingestion timestamp, separately. They differ, and the difference is how you detect a stalled feed.
3. **Attach confidence and method.** A reachability verdict from taint analysis and one from class presence are not the same assertion. The adapter preserves which it was.
4. **Preserve absence explicitly.** A missing field is `unknown`, never a default zero. This is the single most important rule in the component.
5. **Idempotency.** Reprocessing the same event must not create duplicate evidence or double-count.
6. **Validate on ingest.** External feeds are untrusted input. Schema validation, size limits, and rejection of malformed records with an alert rather than a silent drop.

What the adapter deliberately does not do: join, score, deduplicate across sources, or resolve conflicts. Those are the correlation engine's job. Keeping normalization and reasoning apart means a connector bug produces bad records, not bad decisions, and bad records are easier to find.

---

## 3. Component 2: evidence correlation engine

**Job.** Build and maintain the entity graph, and own every join.

### The entity model

```
Vulnerability --affects--> Component --declared_in--> SBOM
                             |                        |
                             |                   attests_to
                             v                        v
                          Image (digest) <------ Provenance
                             |
                        deployed_as
                             v
                         Workload --runs_in--> Environment (cluster/namespace)
                             |
                        owned_by
                             v
                            Team
```

The critical edge is `Image --deployed_as--> Workload`, and it is **one to many**. One digest can run in twelve places with different exposure and different owners. Any model that collapses this to one exposure value per component is wrong, and it is wrong in the direction that hides risk, because the safest deployment will mask the most exposed one.

Resolution rule: **score per finding per workload, then take the maximum across workloads for the finding's headline priority.** Keep the per-workload detail, because the remediation ticket needs to say which deployment is the exposed one.

### Join resolution order

| Order | Join | Confidence on success |
|---|---|---|
| 1 | Running image digest to SBOM digest | High |
| 2 | Project id plus version to workload service id | Medium |
| 3 | Service name plus namespace to registry entry | Low |
| 4 | Repository URL to service | Very low, flag for review |

Every join records which rule fired. When a finding is routed to the wrong team, the first question is which join produced the routing, and if that is not recorded the investigation is guesswork.

### Conflict handling

Sources disagree. The engine needs deterministic rules rather than last-write-wins.

| Conflict | Resolution | Record |
|---|---|---|
| Label criticality differs from CMDB | CMDB wins | Log disagreement, notify owner |
| Two workloads report different exposure for one digest | Take the higher exposure | Keep both, they are both true |
| Layer 1 says not reachable, Layer 3 shows the module loaded | Do not auto-resolve | Escalate. A genuine contradiction worth a human |
| VEX says not affected, new reachability says reachable | Reopen | Stale verdict, see freshness below |
| Two SBOMs for one digest | Reject | Integrity problem, not a data problem |

The third row is the one I would build an alert on. A static analysis verdict contradicted by runtime observation is either a tool bug or an incomplete analysis, and both are worth knowing before an incident tells you.

### Evidence freshness

Every evidence record carries a TTL by type:

| Evidence | TTL | On expiry |
|---|---|---|
| Runtime activity | 24 hours | Mark unknown, raise confidence penalty |
| Deployment and exposure | 6 hours | Mark unknown |
| Ownership and criticality | 30 days | Mark stale, still usable with penalty |
| Reachability analysis | Until the component version changes | Re-run on version change |
| SBOM and provenance | Immutable for that digest | Never expires, it is bound to the artifact |
| Vulnerability intel | Mirror age monitored | Degrade confidence estate-wide |

The distinction in the last two rows matters. An SBOM does not go stale, because it describes an immutable artifact. A deployment observation goes stale in hours. Treating them with one retention policy is how a correlation engine ends up confidently scoring against last month's cluster.

**Stale evidence must never read as safe.** When exposure evidence expires, factor `A` becomes unknown, and unknown is scored conservatively. It does not become zero.

---

## 4. Component 3: contextual risk engine

**Job.** Compute a score, apply overrides, and emit a decision with its evidence attached.

Full treatment including the scaling rubric and worked arithmetic is in [07-risk-model.md](07-risk-model.md). Summarized here for the layer's contract.

### Inputs

Six factors, each 0 to 100, each with a confidence and a source: `C` severity, `E` exploit prediction, `A` exposure, `D` reachability, `B` business criticality, `P` provenance deficit.

### Overrides, in evaluation order

1. **Untrusted provenance.** Verification failed or absent on a protected branch build. Flag untrusted, escalate for review regardless of score. An artifact you cannot attribute is not a scoring problem, it is an integrity incident.
2. **KEV and confirmed deployed.** Escalate to critical. KEV without confirmed deployment escalates to high with mandatory review and a pre-deployment block. Where deployment confidence is low, treat as deployed. Reasoning in [07](07-risk-model.md).
3. **Confirmed active exploitation against our own estate.** Critical, and page someone. This is an incident, not a ticket.
4. **Unowned production workload.** Escalate to the platform team. Cannot be scored normally because there is no destination.

### Uncertainty handling

Missing information is uncertainty, not proof of safety. Making that operational requires three things.

**One, a conservative default per factor.**

| Factor | Unknown default | Reasoning |
|---|---|---|
| C | 70 | Assume high until scored |
| E | 50 | Neutral. Very common because EPSS is CVE-only |
| A | 75 | Assume reachable until proven otherwise |
| D | 60 | Assume reachable-ish. The whole point of the design |
| B | 70 | Assume important until the registry says otherwise |
| P | 100 | Absence of verification is the worst case, not the best |

**Two, a confidence value on the output.** Fraction of factors backed by fresh direct evidence, weighted by factor weight. A score of 62 at 0.4 confidence is a different work item from 62 at 0.95, and the queue must show both.

**Three, an uncertainty band rather than a point.** Score the finding at optimistic and pessimistic defaults for every unknown factor. If the band crosses a priority threshold, the finding needs a human or a data fix, not an automatic assignment.

Worked example from [07](07-risk-model.md): a medium-severity internet-facing finding with unknown reachability scores between 42.65 and 57.65. That band crosses the medium/high boundary. Reporting a single number there is false precision, and it is exactly the case the design exists to handle.

### Output contract

Every decision emits:

```
finding_id, component_purl, image_digest, workload_id,
score, band_low, band_high, confidence,
priority, overrides_applied[],
factors{ value, source, evidence_ts, confidence, unknown }[],
join_rule_used, engine_version, decided_at
```

The `factors` array is the point of the whole layer. When an engineer asks why this is critical, the answer is six rows with sources and timestamps, not a number from a black box. A prioritization engine that cannot explain itself will be overridden by whoever shouts loudest, and then you are back to severity ordering with extra steps.

---

## 5. Failure modes

| Failure | Effect | Control |
|---|---|---|
| Split identity, one service under two project ids | Findings split, both under-prioritized | Canonical identity resolution, orphan reporting |
| Duplicate workloads counted twice | Inflated exposure and ticket volume | Idempotent upsert on workload identity |
| Stale evidence read as safe | False calm, the worst failure this layer has | TTL plus conservative unknown defaults |
| Unknown coerced to zero | Systematic under-scoring | Schema forbids implicit defaults |
| Scoring manipulation via labels | Teams opt out of remediation | CMDB authoritative, disagreements logged |
| One-to-many collapsed | Exposed deployment hidden by a safe one | Score per workload, take the max |
| Webhook loss | Layer 4 drifts from the system of record | Periodic full reconciliation |
| Correlation engine down | Findings unscored, queue stalls | Fail visible. Never fall back to severity-only silently |
| Feed poisoning | Malformed evidence changes scores | Schema validation, anomaly alerting on score distribution |
| Engine version change | Scores shift, nobody knows why | Version in every decision, replay before rollout |

The last two deserve emphasis in an enterprise. A change to the risk engine re-scores the entire portfolio. If that happens silently, every open ticket's priority changes overnight and every service owner loses trust in the system. Score engine versions are deployed like schema migrations: replay against the current evidence set, publish the diff, then cut over.

---

## 6. Enterprise considerations

**Where it runs.** A stateless scoring service plus a durable evidence store. The store is the valuable asset and needs backups, access control and retention. The scoring service is replayable from the store, which is what makes the audit story real.

**Authorization.** The engine reads the entire portfolio. Its credentials are among the most sensitive in the estate. Scope Layer 2 tokens per team where possible, and treat the aggregated store as a high value target with the same patch discipline as Layer 2.

**Determinism and reproducibility.** Same evidence plus same engine version must produce the same score. No wall-clock randomness, no unordered iteration. If a regulator or an internal auditor asks why a finding was deprioritized in March, you must be able to replay March.

**Multi-tenancy.** Team-scoped views over a shared graph. The graph is inherently cross-team, because shared base images cross teams, so isolation happens at the view layer rather than by partitioning the data.

**Cost.** Storage grows with findings times workloads times history. Bound it with retention on decision history while keeping the inputs needed to replay. That is a deliberate tradeoff between audit depth and cost, and it should be a recorded decision rather than an accident.

---

## 7. What I would verify first in a prototype

1. Does one digest running in two namespaces with different exposure produce two scores and the correct maximum. This is the join the whole design rests on.
2. Does removing the exposure collector raise the score rather than lower it. Test the uncertainty rule negatively, because getting it backwards is silent and catastrophic.
3. Can a decision from last week be replayed exactly from stored evidence. If not, there is no audit story.
4. Does a non-CVE finding with no EPSS score get an uncertainty flag rather than a zero. This will be a large fraction of findings in most estates.
