# Comparative Analysis

Qualitative. No benchmarks, no measurements, no scores. The comparison table positions the design against existing tools, then assesses it against the four evaluation criteria, then considers the alternatives a reviewer will raise.

---

## 1. Comparison with existing tools and frameworks

| Technology or framework | Primary capability | What the proposed architecture adds |
|---|---|---|
| OWASP Dependency-Check | Dependency vulnerability identification | Continuous inventory and production context |
| Trivy | Dependency, container and configuration scanning | Centralized correlation and remediation governance |
| Snyk | SCA and developer-oriented vulnerability management | Cross-platform enterprise deployment context |
| OWASP Dependency-Track | Component inventory and vulnerability management | Reachability, ownership and runtime exposure in the risk decision |
| SLSA | Software provenance and build integrity | Provenance evidence connected to vulnerability prioritization |
| in-toto | Supply chain activity verification | Verification evidence integrated into enterprise risk decisions |
| Proposed architecture | Context-aware vulnerability management and remediation | The above combined within a unified workflow |

The right hand column describes what the design adds on top of each tool, not what the tool cannot do. Several of these tools can be extended toward the same outcome. The honest argument is about effort and fit at enterprise scale, not about capability gaps that cannot be closed.

Two clarifications a reviewer will want:

**Trivy and Grype are scanners, not platforms.** Comparing them to an architecture is a category mismatch. O'Donoghue et al. (2024) compares them to each other, which is the appropriate comparison. This design is not competing with a scanner, it is consuming one.

**SLSA and in-toto are complementary, not competing.** They produce evidence the design consumes. They are dependencies of the architecture, not alternatives to it.

The sharper framing: this is not a better scanner or a better inventory platform. It is a **join and decision layer** over tools the enterprise already runs. That is a smaller and more defensible claim.

---

## 2. Assessment against the four evaluation criteria

Reasoning with counterarguments. No measurements exist. This is a design assessment, not an evaluation with outcomes.

### Criterion 1: security coverage across the lifecycle

**Argument for.** The design covers build integrity, component inventory, vulnerability intelligence, deployment exposure and remediation verification. Few single tools span all five. The provenance-to-prioritization link is genuinely uncommon: most estates verify signatures at admission and then never use that fact again in a risk decision.

**Argument against.** Coverage is broad and shallow in places. Reachability is consumed from a commercial tool rather than provided. CI plugin compromise, maintainer social engineering and first party code flaws are all uncovered. Adding layers does not add depth where the underlying signal is weak.

**Assessment.** Broader than any single tool in the table, weaker than the sum of its parts suggests, because the layers are joined but not independently strong.

### Criterion 2: integration complexity

**Argument for.** API-first, incremental adoption, no replacement of existing tooling. The evidence contract means each layer can be adopted independently.

**Argument against.** This is the design's weakest criterion. Five layers, at least eight distinct tools, four external intelligence feeds, a custom service with no reference implementation, and a normalized schema to build. Every join is a place identity can mismatch. The custom correlation engine is the entire core contribution and it is also the entire maintenance burden, with no vendor to escalate to.

**Assessment.** Higher complexity than any single-tool alternative, and the complexity is concentrated in the component that has to be written from scratch. This is the primary cost of the design and an honest paper says so.

### Criterion 3: operational efficiency in prioritization and remediation

**Argument for.** This is where the design should win. Joining exposure, reachability and ownership before ticket creation addresses the actual reason triage queues fail. The worked arithmetic in [07](07-risk-model.md) shows the motivating case reordered correctly: 57.65 for the exposed medium against 46.30 for the undeployed critical.

**Argument against.** Entirely contingent on reachability quality and ownership completeness. If reachability is class presence dressed as call path analysis, factor `D` is noise with a coefficient. If 40 percent of workloads have no owner, 40 percent of tickets have no destination. Neither is a technical problem the architecture can solve.

**Assessment.** Plausible and unproven. The mechanism is sound. The benefit is hostage to two data quality problems that live outside the architecture.

### Criterion 4: scalability and maintainability

**Argument for.** Stateless scoring, durable evidence store, replayable decisions, layer independence. Sound shape.

**Argument against.** The one-to-many finding-to-workload join multiplies storage by workload count. A base image CVE across 200 services is 200 correlation records before aggregation. Score engine version changes re-score the entire portfolio. Neither has been load tested because nothing was built.

**Assessment.** Architecture is scalable in shape. Actual limits unknown, and the multiplication factor is the thing to measure first.

---

## 3. Alternatives considered

A comparative analysis that only compares to tools is incomplete. The real alternatives are other designs.

| Alternative | What it gives up | When it is the better choice |
|---|---|---|
| CEL policies inside Dependency-Track over pushed attributes | One-to-many joins, independent audit replay, separation of record and opinion | Small to mid estate, few clusters, limited platform engineering capacity |
| Buy a commercial platform with reachability and deployment context | Vendor neutrality, weight control, cross-tool joining | Capacity to pay exists and capacity to build does not |
| Build the correlation in a data warehouse over existing tool exports | Real-time re-scoring, webhook-driven promotion | Prioritization is a weekly reporting exercise rather than a live queue |
| Do nothing technical, fix ownership metadata and process | The automated join | Ownership coverage is poor. Often the highest return first move, and not a technology project |

That last row deserves more respect than it usually gets. If 40 percent of production workloads have no recorded owner, fixing that spreadsheet will reduce real risk more than any scoring engine, because it converts findings that cannot be routed into findings that can. The architecture assumes that work is already done. In most enterprises it is not.

---

## 4. What would make this architecture unnecessary

Stating the falsification conditions is more useful than defending the design.

1. **Dependency-Track grows first-class deployment context with one-to-many workload joins.** Then Layer 4 collapses into policy expressions and the custom service is unjustified.
2. **Commercial reachability becomes accurate enough to trust as a gate.** Then the reachability rubric collapses to a boolean and much of the model's nuance is unnecessary.
3. **A standard emerges for deployment-aware VEX.** Then the correlation is expressible in CycloneDX itself and the adapter's normalization job largely disappears.
4. **The estate is small enough that a competent analyst holds the context in their head.** Then the join is a person and the architecture is overhead.

None of these is far-fetched. The design is a response to a specific gap at a specific scale, and it should be presented that way rather than as a general improvement.
