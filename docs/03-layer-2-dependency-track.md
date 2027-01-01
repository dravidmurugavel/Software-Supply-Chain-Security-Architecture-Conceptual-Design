# Layer 2: OWASP Dependency-Track v5.2.3

**Purpose.** Be the system of record for what components exist in which project version, and what is known about those components. Nothing else.

**Status.** Proposed design. Capability claims below are checked against vendor documentation and cited.

---

## 1. The scope decision that matters most

Dependency-Track is the inventory and intelligence authority. It is **not** the prioritization authority. That belongs to Layer 4.

This split is deliberate and it is the first architectural decision in [../architecture/decision-records.md](../architecture/decision-records.md). The reasoning:

- Dependency-Track knows what is in an artifact. It does not know what is running in a cluster, who owns it, or whether it faces the internet. Those are not facts about the artifact.
- If prioritization logic lives inside the inventory platform, every contextual input has to be pushed into it, and the inventory becomes a mutable opinion rather than a record.
- An auditor asking "what was in version 1.4.2" needs an answer that does not change when a deployment scales down.

Layer 2 answers *what is there and what is known*. Layer 4 answers *what to do about it*. Keeping those separate is what makes the inventory trustworthy.

---

## 2. Verified capabilities in the pinned version

| Capability | Status in v5 | Source |
|---|---|---|
| CycloneDX SBOM, HBOM, VEX, VDR consume and produce | Native | [features](https://dependencytrack.org/features/) |
| CEL expression policy engine, breaks build on fail | New in v5 | [features](https://dependencytrack.org/features/), [5.0 release](https://dependencytrack.org/news/dependency-track-5-0/) |
| Vulnerability policies, auto-audit or suppress before analyst review | New in v5 | [features](https://dependencytrack.org/features/) |
| EPSS integration | Present | [features](https://dependencytrack.org/features/) |
| KEV catalog mirroring | New in 5.1.0 | [5.1 release](https://dependencytrack.org/news/dependency-track-5-1/) |
| Component-scoped VEX export | 5.1.0 onward | [5.1 release](https://dependencytrack.org/news/dependency-track-5-1/) |
| REST API | Present, API-first design | [features](https://dependencytrack.org/features/) |
| Webhook notifications, CEL-filtered on any field | Present | [features](https://dependencytrack.org/features/) |
| OIDC, Active Directory, LDAP, configurable retention | Present | [features](https://dependencytrack.org/features/) |

### Two platform characteristics the design accounts for

**EPSS is CVE-only.** EPSS scores are assigned only to published CVEs. Findings sourced from GitHub Advisories, OSV or Snyk carry no EPSS score ([community usage notes](https://docs.dependencytrack.org/usage/community-usage-examples/)). In a Node, Go or Rust estate a large share of findings arrive via GHSA. For those, factor `E` is **missing, not zero**. Treating it as zero subtracts up to 20 points from the risk score and quietly deprioritizes an entire class of findings. Quantified in [07-risk-model.md](07-risk-model.md).

**KEV matching resolves through aliases.** CISA and ENISA EU catalogs mirror by default, VulnCheck is opt-in with a free token. Matching runs on CVE ID and resolves through aliases, so a CISA assertion against CVE-2021-44228 also flags the GHSA record for the same flaw ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)). The KEV override can therefore fire on a finding that has no EPSS score, which is exactly where the override earns its place.

---

## 3. Step by step

### Step 2.1 Ingest the BOM

Illustrative:

```bash
curl -X PUT "https://dtrack.example.internal/api/v1/bom" \
  -H "X-Api-Key: ${DT_TOKEN}" \
  -F "project=${PROJECT_UUID}" \
  -F "bom=@sbom.cdx.json"
```

Design rules for ingestion:

| Rule | Reason |
|---|---|
| One project per deployable unit, not per repository | Layer 3 joins per workload. A repository-level project cannot be joined |
| Project version carries the image digest | The digest is the only reliable join key |
| Disable `autoCreate` in production pipelines | Auto-creation turns a typo in a project name into a permanent phantom project, and phantom projects dilute every portfolio metric |
| Use a per-team API token | A single global token means any CI job can read the entire portfolio |
| Make ingestion idempotent and retried | A failed upload must not look like a clean project |

That last point is a real failure mode. If the upload fails and the pipeline continues, the project retains its previous SBOM and the dashboard shows the old, possibly cleaner, inventory. Ingestion failure must be a pipeline failure.

### Step 2.2 Inventory and dependency graph

Dependency-Track maintains direct and transitive components per project version. The transitive graph is the part with operational value, because it answers the question that comes up during every incident: *which of our services include this library at all.*

For that question to be answerable in minutes rather than days, the inventory has to be complete across the estate, which is an adoption problem rather than a tool problem. See [09-enterprise-adoption.md](09-enterprise-adoption.md).

### Step 2.3 Vulnerability matching

Matching happens against configured intelligence sources. The engineering detail that decides whether this works is identifier quality.

| Identifier | Matching behaviour | Failure mode |
|---|---|---|
| Package URL (purl) | Precise when the ecosystem and namespace are correct | A wrong namespace produces a silent false negative |
| CPE | Broad, version-range based | Prone to both false positives and misses on non-standard naming |
| Hash | Exact component identity | Only useful when the intel source publishes hashes |

The practical consequence: **a clean report is not evidence of absence.** It may mean the purl was wrong. Any prototype should include a deliberately vulnerable component with a known CVE as a positive control, to confirm matching works before trusting a clean result.

### Step 2.4 CVSS, EPSS and KEV

Three different kinds of statement, and conflating them is the most common analytical error in vulnerability management:

| Metric | What it asserts | Time direction | Common misreading |
|---|---|---|---|
| CVSS | Potential impact if exploited | Hypothetical | Read as urgency |
| EPSS | Probability of exploitation activity in the next 30 days, for a CVE | Predictive | Read as probability *you* get hit, which depends on your exposure, not on the CVE |
| KEV | Exploitation has been observed | Past and present | Read as a severity score |

KEV is the only one of the three that reports something that has already happened rather than a prediction ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)). That is why the design gives it override authority, scoped as described in [07-risk-model.md](07-risk-model.md).

### Step 2.5 CEL policy enforcement

Component policies evaluate expressions and can break the build. Vulnerability policies can automatically audit or suppress findings before they reach an analyst or trigger a notification ([features](https://dependencytrack.org/features/)).

The second capability is powerful and dangerous. Auto-suppression is a machine making an affect decision with no human in the loop, and it happens **before** analyst review. If a policy is too broad, findings disappear silently and nobody knows what was missed.

Policy governance for this design:

| Requirement | Reason |
|---|---|
| Policies in version control, reviewed like code | A suppression rule is a security decision. Treat it as one |
| Every auto-suppression emits an audit record with the rule id | Otherwise suppression is indistinguishable from absence |
| No auto-suppression on KEV-listed findings | Never let a rule silently dismiss observed exploitation |
| Suppression rules carry an expiry and a named owner | Rules written for one incident outlive the incident by years |
| Report suppression counts per rule per week | A rule suppressing 4000 findings is either excellent or broken, and you must know which |

### Step 2.6 VEX and analysis history

This is the durable record of decisions. VEX states whether a vulnerability affects a product; analysis history records who decided, when, and on what basis.

From 5.1.0, exports reference the affected components and carry their identities, and imports no longer demand an exact match on the vulnerability source name, so documents from other tools apply cleanly ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)).

For this architecture that is not a detail. Layer 5 writes back a verdict after remediating one component in a service that may contain the same CVE in three components. Component-scoped VEX records which component the decision was about. Project-scoped VEX would mark all three resolved.

Analysis state discipline:

| State | When it is legitimate | Evidence required |
|---|---|---|
| `NOT_AFFECTED` | Reachability or configuration proves non-affect | Method, tool version, timestamp, reviewer |
| `FALSE_POSITIVE` | Identifier matching was wrong | The correct identifier and why it mismatched |
| `IN_TRIAGE` | Under investigation | Owner and a due date |
| `EXPLOITABLE` | Confirmed reachable and exposed | Reachability evidence |
| `RESOLVED` | Component updated and verified deployed | New digest, new SBOM, closure evidence |

A `NOT_AFFECTED` verdict with no evidence attached is a suppression, not an analysis, and Layer 4 treats it as one.

### Step 2.7 REST and webhooks as the integration surface

Webhooks filtered with CEL on any field ([features](https://dependencytrack.org/features/)) are the natural push mechanism into Layer 4. Subscription set:

| Event | Why Layer 4 needs it |
|---|---|
| New finding | Score it |
| Finding severity or EPSS changed | Re-score |
| KEV status changed | Re-evaluate the override |
| Analysis state changed | Re-score, and check whether a suppression removed a real risk |
| BOM consumed | New inventory, possibly new components |
| Policy violation | Feed the gate decision back into the record |

Use webhooks for change notification and the REST API for reconciliation. Webhooks get lost. A periodic full reconciliation is what stops Layer 4's view from drifting away from the system of record, and it is the difference between a demo and something you can operate.

---

## 4. Failure modes

| Failure | Downstream effect | Control |
|---|---|---|
| Intel mirror stale or failing | New CVEs invisible, portfolio looks clean | Monitor mirror age, expose it to Layer 4 as a confidence input |
| purl namespace wrong | Silent false negative | Positive control component in a test project |
| `autoCreate` left on | Phantom projects, diluted metrics | Disable in production tokens |
| Global API token | Any job reads the whole portfolio | Per-team scoped tokens, rotated |
| Over-broad vulnerability policy | Findings vanish before review | Governance table above, suppression reporting |
| Project sprawl, one per branch | Inventory unusable, licence and capacity cost | Project per deployable unit, retention policy |
| Ingestion failure ignored | Stale SBOM presented as current | Fail the pipeline, alert on ingestion age |
| Platform unpatched | Full portfolio exposed via auth bypass | Tighter patch SLA than the apps it monitors |
| Database growth unmanaged | Query latency, failed ingests | Retention configuration, capacity planning |

---

## 5. Enterprise considerations

**Tenancy and access.** Portfolio access control per team, mapped from OIDC groups. In a 300 team organization, a flat permission model means every engineer can see every other team's unpatched findings, which is an internal information disclosure problem and occasionally a contractual one.

**Air-gapped deployment.** Offline intelligence mirroring is the hard requirement. The design consequence is that Layer 4 must receive mirror age as evidence and degrade confidence rather than assuming freshness. A clean air-gapped portfolio with a three week old mirror is not a clean portfolio.

**Migration.** v5 introduces breaking changes and a documented v4 to v5 migration path ([download](https://dependencytrack.org/download/)). Any enterprise on v4 is doing a migration project, not an upgrade. Budget it as such, and note that the CEL policy engine does not exist on v4, so a design that assumes CEL cannot be partially adopted on the old version.

**Retention.** Configurable data retention exists ([features](https://dependencytrack.org/features/)). Set it deliberately: audit and compliance usually want analysis history kept far longer than raw finding churn. Deleting analysis history to save space destroys the evidence trail that section 2.6 exists to build.

**The platform's own supply chain.** Dependency-Track is a Java application with its own dependencies. Point it at itself. It is the most honest test of the design and it is a good story for a reviewer.

---

## 6. What Layer 2 deliberately does not do

- Does not know whether a component is deployed. That is Layer 3.
- Does not know who owns the service. That is Layer 3 and the CMDB.
- Does not compute contextual risk. That is Layer 4.
- Does not decide remediation order. That is Layer 4 and Layer 5.
- Does not verify that a fix reached production. That is Layer 5.

Every one of those is a thing a vendor will tell you the platform does. Being precise about the boundary is what makes the rest of the architecture necessary rather than decorative.
