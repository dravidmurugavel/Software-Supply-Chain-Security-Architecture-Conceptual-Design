# Limitations and Validation Plan

What is unproven, what would prove it, and what would falsify it. Written to be attacked.

---

## 1. The headline limitation

**Nothing was built.** No prototype, no deployment, no configuration, no ingestion logs, no measurements. The methodology states that no experimental validation or measured performance improvement is claimed. Everything in this repository is a proposal. Tool capability claims are verified against vendor documentation and cited. Design decisions are mine and arguable. The performance benefits are hypotheses.

---

## 2. Limitations of the design

| Limitation | Consequence |
|---|---|
| Not validated by deployment or controlled experiment | No claim of benefit is supportable yet |
| Effectiveness depends on SBOM generation quality | Wrong inventory produces wrong findings, and no downstream layer detects it |
| Effectiveness depends on vulnerability intelligence | Stale or incomplete feeds produce false calm |
| Effectiveness depends on reachability analysis | Factor `D` is the core contribution's load bearing input |
| Effectiveness depends on production telemetry | Factors `A` and `B` degrade to guesswork without it |
| Risk thresholds and weights need real world testing | The model is currently a plausible proposal |

---

## 3. Design dependencies and open risks

These are the places the architecture can fail without any component being broken.

**D1. EPSS coverage is partial and the gap is systematic.** EPSS is assigned only to published CVEs, not to GHSA, OSV or Snyk sourced findings ([community usage notes](https://docs.dependencytrack.org/usage/community-usage-examples/)). The model treats missing `E` as uncertainty. Defaulting it to zero would lower those scores by up to 20 points and deprioritize whole ecosystems silently. Quantified in [07](07-risk-model.md).

**D2. Reachability is consumed, not provided.** The design consumes reachability from SAST/SCA tooling. Grgic et al. (2026) distinguishes structural exposure, class presence, call path reachability and taint paths. Much tooling marketed as reachability sits at class presence. If the input is level two and the model treats it as level three, the core contribution is measuring the wrong thing with a coefficient on it.

**D3. Ownership completeness is a prerequisite outside the architecture.** A finding with no owner has an expected remediation time of infinity. This is a spreadsheet and governance problem, and it is the most likely reason a real deployment stalls.

**D4. Factors are correlated and the model may double count.** Exposure, reachability and criticality move together. A linear additive model over correlated inputs over-weights the shared concept.

**D5. The model is gameable through metadata.** Four of six factors derive from team-influenced data. CMDB authority mitigates, it does not eliminate.

**D6. Non-Kubernetes estates need their own collectors.** Most enterprises have VMs, serverless and older things. The contract is source-agnostic; only the Kubernetes collectors are designed here.

**D7. Shaded, vendored and statically linked dependencies can be invisible.** A shaded jar can produce an SBOM with no matching purl. That is a false negative no contextual layer can fix.

**D8. Air-gapped freshness cannot be assumed.** Offline intel mirroring degrades and Layer 4 must know the mirror age rather than assuming a clean portfolio.

**D9. No ground truth exists for prioritization accuracy.** There is no labelled dataset of which findings were genuinely exploitable in a given enterprise. Section 6 addresses constructing a partial one.

**D10. The security platform is itself a target.** Dependency-Track 5.0.0 to 5.2.2 accepted OIDC access tokens issued to other applications ([GHSA-58v4-33qg-wxj8](https://offensive360.com/discoveries/ghsa-58v4-33qg-wxj8-dependency-track-oidc-login/)). The architecture concentrates sensitive knowledge in one place and must defend it accordingly.

---

## 4. Prototype plan

Future work is a prototype in a simulated enterprise environment integrating Dependency-Track v5.2.3, Jenkins, Syft, Kubernetes and an external contextual risk engine. Concretely:

### Environment

| Component | Choice | Note |
|---|---|---|
| CI | Jenkins | As specified |
| SBOM | Syft, CycloneDX JSON | Image-derived and source-derived |
| Inventory | Dependency-Track v5.2.3 | Pinned deliberately, see the OIDC rationale |
| Signing | Cosign plus SLSA provenance | Keyless federation preferred over static keys |
| Runtime | Kubernetes, 2 clusters, 3 namespaces | Enough to exercise one-to-many joins |
| Collector | Read-only Kubernetes watcher plus an eBPF or Falco source | Metadata only, no payloads |
| Correlation | Custom service plus a durable evidence store | The thing being tested |
| Ticketing | Jira or a mock with the same contract | Volume behaviour is what matters |
| Updates | Renovate | Auto-merge disabled initially |

### Test applications

At least six services, chosen to exercise the failure modes rather than to look impressive:

1. Java service with a known reachable CVE, internet-facing, tier-1. The positive case.
2. Java service with the same CVE in an unreachable code path. The false positive case.
3. Node service with a GHSA-only finding and therefore no EPSS. Tests D1.
4. Service on a shared vulnerable base image, replicated across many workloads. Tests aggregation.
5. Batch job with no Service and no ingress. Tests exposure zero versus unknown.
6. Service with no registry owner. Tests orphan escalation.

Plus a deliberately tampered artifact and a deliberately empty SBOM, because negative controls are the point.

---

## 5. Experiments

| # | Question | Method | Falsifies |
|---|---|---|---|
| E1 | Does the join work | Compare build digest to running imageID across all workloads | The central architectural claim |
| E2 | Does one-to-many scoring work | Deploy one digest to two namespaces with different exposure, check two scores and the max | The correlation model |
| E3 | Does unknown raise rather than lower | Remove the exposure collector, observe score direction | The uncertainty principle |
| E4 | Does missing EPSS flag rather than zero | Ingest a GHSA-only finding, inspect factor `E` | D1 |
| E5 | Does aggregation hold | One base CVE across many services, count tickets | Ticket volume survivability |
| E6 | Does closure require deployment | Merge a fix, do not deploy, check ticket state | The verification claim |
| E7 | Does promotion work | Add an Ingress to a low finding's workload, check it promotes without human action | The main value proposition |
| E8 | Is scoring stable | Perturb each weight by 0.05, count band changes | Model fitness for driving SLAs |
| E9 | Are decisions replayable | Re-score last week's evidence with last week's engine version, compare | The audit claim |
| E10 | Does the gate fail closed | Tamper an artifact, confirm verification rejects it | Whether integrity controls are real |

E3, E6 and E7 are the three I would run first. Each tests a claim that is easy to state and easy to get silently wrong.

---

## 6. Metrics and the ground truth problem

The measures to collect in real-world testing:

| Metric | Definition | Difficulty |
|---|---|---|
| Time to identify and prioritize | Ingestion timestamp to decision timestamp | Easy |
| MTTR | Decision timestamp to **verified deployment** timestamp, not ticket close | Easy if verification is real |
| Reduction in manually reviewed findings | Findings auto-classified with no human read, divided by total | Easy but gameable. Suppressing everything scores perfectly |
| SBOM ingestion and correlation latency | Per stage percentiles, not means | Easy |
| Accuracy of contextual prioritization | Requires ground truth | **Hard. See below** |
| Integration overhead and resource utilization | Added pipeline seconds, added infrastructure cost, added API load | Easy |

### Constructing partial ground truth

There is no labelled dataset. Three imperfect approaches, in order of credibility:

1. **Deliberate seeded vulnerabilities.** Deploy services with known reachable and known unreachable flaws, verified by hand. Gives real precision and recall on a small, artificial set. Honest and limited.
2. **Expert blind labelling.** Sample findings, have two engineers independently determine exploitability with full code and deployment access, measure inter-rater agreement first. If they disagree often, the concept is not well defined enough to measure, which is itself a finding worth reporting.
3. **Retrospective on real incidents.** Which findings would have predicted them. Strongest evidence, smallest sample, and unavailable in a simulated environment.

Report precision and recall separately. A model that suppresses aggressively looks efficient on volume and is dangerous on recall. The reduction-in-manually-reviewed metric is meaningless without a recall figure beside it.

---

## 7. Threats to validity

| Threat | Why it matters |
|---|---|
| Simulated estate is not an enterprise | Ownership coverage near 100 percent in a lab, often below 70 in reality. The lab flatters the design |
| Seeded vulnerabilities are cleaner than real ones | Real reachability is ambiguous. Seeded cases are usually decidable |
| Small service count | Six services do not exercise aggregation or storage multiplication |
| Author designed both the model and the test | Confirmation bias. Blind labelling and pre-registered thresholds mitigate |
| Reachability tool chosen by the author | Tool quality dominates the result. Test at least two |
| No adversarial pressure | Nobody tried to game the labels. Real teams will |

---

## 8. What would falsify the design

Stating this is more useful than defending it.

1. **Reachability inputs are mostly class presence.** Then `D` cannot support its weight and the core contribution is a relabelled severity sort.
2. **Weight perturbation reorders a large fraction of the queue.** Then the model is too unstable to drive SLAs and the thresholds are theatre.
3. **Ownership coverage cannot be raised above roughly 70 percent.** Then most tickets have no destination and the join produces unusable output regardless of accuracy.
4. **Analysts in shadow mode disagree with the ordering more than they agree.** Then the model encodes the wrong theory of risk.
5. **Dependency-Track adds first-class workload-aware context.** Then a custom correlation service is unjustified engineering.
6. **Integration overhead exceeds the triage time saved.** Then the design costs more than it returns, which is the only objection a business will actually raise.

Any one of these is a publishable negative result. A conceptual architecture that names its own falsification conditions is worth more than one that only lists future work.
