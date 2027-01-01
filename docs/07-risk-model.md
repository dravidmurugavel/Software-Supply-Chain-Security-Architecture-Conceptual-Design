# Contextual Risk Model

The formula, the scaling rubric, the thresholds, and worked arithmetic. Every number below was computed, not estimated.

**Status.** Conceptual. Weights and thresholds are a starting proposal and require real-world calibration. The rubric is part of this design.

---

## 1. Canonical model

```
R = 0.25C + 0.20E + 0.20A + 0.15D + 0.10B + 0.10P

C   CVSS severity, scaled
E   EPSS exploit probability, scaled
A   application exposure
D   dependency reachability
B   business criticality
P   provenance deficit = 100 - provenance assurance

all factors 0 to 100, weights sum to 1.00, R in [0, 100]
```

Every term increases risk. Provenance enters as a **deficit** so that a fully verified artifact contributes zero and an unverifiable one contributes the maximum. A model where every term points the same direction is easier to reason about and harder to implement incorrectly.

The weights encode the design's argument: severity matters, but exposure and reachability together carry 0.35, more than severity alone. That is the mechanism that lets a reachable medium-severity finding outrank an unreachable critical one.

---

## 2. Scaling rubric

All factors are 0 to 100. Four of them are categorical judgements, so each level has a discrete score and an evidence requirement. Without a rubric, two teams produce different scores for the same finding and the model is unreproducible.

### C, severity

`C = CVSS_base * 10`. Use the highest available base score, prefer v3.1 or v4.0 over v2, and record which. If no CVSS exists, `C` is unknown, not zero.

### E, exploit prediction

`E = EPSS * 100`. EPSS is a 0 to 1 probability of exploitation activity in the next 30 days.

**Coverage caveat.** EPSS is assigned only to published CVEs. Findings from GitHub Advisories, OSV or Snyk carry no EPSS score ([community usage notes](https://docs.dependencytrack.org/usage/community-usage-examples/)). In a Node, Go or Rust estate that is a large share of findings. For those, `E` is **unknown**. Section 6 quantifies what happens if you get this wrong.

### A, exposure

| Level | Condition | A |
|---|---|---|
| Public, unauthenticated | Internet reachable, no edge auth | 100 |
| Public, authenticated | Internet reachable behind auth | 75 |
| Internal cross-namespace | Reachable from other teams | 50 |
| Cluster-internal only | Same namespace only | 25 |
| No inbound path | Batch, worker, no Service | 0 |
| Unknown | Collector cannot determine | 75, confidence penalty |

Evidence: Service, Ingress or Gateway, NetworkPolicy, load balancer config, ideally an external reachability check.

### D, reachability

Mapped to the four levels Grgic et al. (2026) distinguishes, rather than pretending this is boolean.

| Level | Evidence | D |
|---|---|---|
| Taint path confirmed | Attacker-controlled data reaches the sink | 100 |
| Call path confirmed | Entry point reaches the affected function | 85 |
| Class or symbol loaded in a running process | Runtime observation | 65 |
| Class present in artifact, not observed loaded | Static presence only | 45 |
| Structural dependency only | In the graph, nothing more | 25 |
| Confirmed not reachable | Documented analysis, method recorded | 0 |
| Unknown | No analysis available | 60, confidence penalty |

The gap between 25 and 85 is the whole point. An SBOM alone gives you 25. Tooling that confirms a call path gives you 85. Treating both as "vulnerable" is the failure mode the architecture addresses.

### B, business criticality

| Tier | Definition | B |
|---|---|---|
| tier-1 | Revenue, regulated data, or safety impact | 100 |
| tier-2 | Customer-facing, non-transactional | 70 |
| tier-3 | Internal business tooling | 40 |
| tier-4 | Dev, test, experiment | 10 |
| Unknown | No registry entry | 70, plus orphan escalation |

Authority is the CMDB, not the workload label. See [04](04-layer-3-production-visibility.md).

### P, provenance deficit

| State | Assurance | P |
|---|---|---|
| Signed, attested, verified against the expected identity | 100 | 0 |
| Signed and verified, no provenance attestation | 70 | 30 |
| Signed, verification inconclusive | 40 | 60 |
| Unsigned, protected branch | 0 | 100 |
| Verification failed | 0 | 100, plus untrusted override |

---

## 3. Overrides

Applied after scoring, in this order.

| Order | Condition | Effect |
|---|---|---|
| 1 | Provenance verification failed | Untrusted flag, integrity investigation, regardless of R |
| 2 | KEV-listed **and confirmed deployed** | Critical |
| 3 | Confirmed active exploitation against our estate | Critical, incident process |
| 4 | Production workload with no owner | Escalate to platform team |

### Why the KEV override is scoped to deployment

KEV is the only input that reports something that has already happened rather than a prediction ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)), which justifies strong treatment. But an unconditional override would make a KEV CVE on an unmerged branch critical, ahead of an exploitable non-KEV flaw on a public endpoint. That reintroduces the failure the design exists to remove: ordering by catalogue membership rather than by deployment reality.

The counterargument is real: deployment telemetry is imperfect, and an undeployed component can be deployed tomorrow by someone who does not know it is there.

Resolution: undeployed KEV findings escalate to **high with mandatory review and a pre-deployment block**, not to critical. That keeps the urgency without flooding the critical queue with things nobody is running. If deployment confidence is low, treat as deployed. Validate empirically by counting how many KEV findings are undeployed.

---

## 4. Thresholds

| Band | R | Action |
|---|---|---|
| Critical | 75 and above | Individual ticket, 7 to 14 day SLA |
| High | 55 to 74.99 | Individual ticket, 30 day SLA |
| Medium | 35 to 54.99 | Service hygiene backlog |
| Low | below 35 | Scheduled maintenance |

Unvalidated. The constraint that should actually set them is capacity, not elegance. If the model produces 400 critical-and-high findings and the organization closes 15 a week, the queue is 27 weeks deep on day one and the thresholds are wrong regardless of how defensible the weights are.

---

## 5. Worked examples

All computed. `P` is the deficit column.

| Case | C | E | A | D | B | Assurance | P | R | Band |
|---|---|---|---|---|---|---|---|---|---|
| A. Public, KEV, taint path confirmed | 98 | 94 | 100 | 100 | 90 | 100 | 0 | **87.30** | Critical |
| B. Same CVE, undeployed branch | 98 | 94 | 0 | 0 | 30 | 100 | 0 | **46.30** | Medium |
| C. CVSS 5.3, public, reachable | 53 | 2 | 100 | 100 | 90 | 100 | 0 | **57.65** | High |
| D. Unsigned artifact, mid severity | 70 | 10 | 50 | 50 | 50 | 0 | 100 | **52.00** | Medium, untrusted flag |
| E. Identical to D but fully signed | 70 | 10 | 50 | 50 | 50 | 100 | 0 | **42.00** | Medium |

Three things to read out of this table.

**C outranks B, 57.65 against 46.30.** That is the motivating example, reproduced arithmetically. A medium-severity flaw on a public reachable endpoint beats a critical-severity flaw in something nobody deployed. Severity-only ordering gets this backwards. The weighted model gets it right.

**D scores higher than E, 52.00 against 42.00.** Identical findings, the only difference is provenance. The unsigned artifact carries more risk, which is the correct direction, and verification failure additionally raises the untrusted override.

**Case A reaches 87.30 with every factor near maximum**, confirming the scale spans the full 0 to 100 range.

---

## 6. Uncertainty, worked

### Reachability unknown, case C

| Assumption for D | R |
|---|---|
| Optimistic, D = 0 | 42.65 |
| Conservative default, D = 60 | 51.65 |
| Pessimistic, D = 100 | 57.65 |

The band spans 42.65 to 57.65, crossing the medium/high boundary at 55. Reporting a single number here is false precision. This finding needs a reachability answer or a human decision, and the queue must say so rather than showing 51.65 as though it were measured.

### Missing EPSS, case C

| Assumption for E | R |
|---|---|
| E = 0, the wrong default | 57.25 |
| E = 50, neutral | 67.25 |
| E = 100, worst case | 77.25 |

A 20 point spread, and the wrong default pushes the finding **down** a band. Since EPSS is CVE-only, this affects every GHSA-only finding in the estate. Defaulting missing EPSS to zero systematically deprioritizes entire ecosystems, silently, and nothing in the output would reveal it. The schema therefore forbids implicit defaults and marks the factor unknown.

---

## 7. Model limitations and open questions

Honest limitations, because a model presented without them will be dismantled by the first reviewer who thinks about it for ten minutes.

**The weights are a proposal.** 0.25 for severity and 0.20 for exposure is a judgement, not a finding. No sensitivity analysis has been done. Small weight changes will reorder findings near band boundaries, and those are exactly the findings people argue about.

**The factors are correlated, so the model may double count.** Exposure and reachability move together. Business criticality and exposure move together. A linear additive model over correlated inputs over-weights whatever concept they share. A defensible next step is to test whether `A` and `D` should be a single combined factor rather than two.

**No exploit maturity term.** EPSS predicts activity, not whether a working exploit is public and trivial to run. A KEV entry with a Metasploit module and one requiring a bespoke chain are treated identically.

**No compensating control term.** Deliberate: controls change the evidence, not the score. But it means the model cannot express "reachable and exposed, but behind a WAF rule that blocks this specific pattern" except by lowering confidence.

**It is gameable.** Four of six factors derive from metadata that teams can influence. The CMDB authority rule and disagreement logging mitigate this, they do not eliminate it.

**Linear and additive.** A finding that is unreachable should arguably score near zero regardless of severity, and a multiplicative gate on `D` would express that better than an additive 0.15 weight. Worth testing in the prototype. The additive form is kept because it is transparent and reproducible.

**No ground truth exists for validation.** There is no labelled dataset of "which findings were actually exploitable in this enterprise". [10-limitations-and-validation.md](10-limitations-and-validation.md) addresses how to construct a partial one.

---

## 8. What to validate first

1. **Weight sensitivity.** Perturb each weight by plus and minus 0.05 and measure how many findings change band. If a 0.05 change reorders 30 percent of the queue, the model is not stable enough to drive SLAs.
2. **The `A` and `D` correlation.** Measure it on real data. If it is above 0.8, combine them.
3. **Unknown defaults.** Confirm every unknown raises rather than lowers the score. This is the failure that hides.
4. **Threshold calibration against capacity.** Set bands so the critical-and-high arrival rate matches measured closure rate, then check whether the resulting exclusions are acceptable to the business.
5. **The KEV override scope.** Count how many KEV findings are undeployed. If it is most of them, the scoping is justified empirically rather than by argument.
