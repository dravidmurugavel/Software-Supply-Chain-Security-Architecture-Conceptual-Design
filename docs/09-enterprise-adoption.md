# Enterprise Adoption

How this gets rolled out in an organization with existing tools, existing teams, existing change process and no appetite for a big bang. The strategy is integration rather than replacement: API-first connections, incremental adoption, and clear separation of responsibilities between tools.

**Status.** Proposed. No rollout was performed.

---

## 1. The ordering principle

Adopt in the order that produces usable evidence, not in the order the layers are numbered.

Layer 4 is the contribution and it is the **last** thing to build, because it is worthless without the three evidence sources it consumes. A correlation engine over incomplete evidence produces confident wrong answers, which is worse than no engine.

---

## 2. Phases

### Phase 0: prerequisites, before any tooling

The unglamorous phase that decides whether the rest works.

| Prerequisite | Test that it is done |
|---|---|
| Service registry with an owner for every production workload | Percentage of production workloads with a valid owner. Target above 95 |
| Business criticality assigned by a business owner, not the service team | Every tier-1 service has a named acceptor |
| Deployments reference immutable digests | Sample 20 workloads, compare requested image to running imageID |
| Admission policy requires service-id and owner labels | Unlabelled workload cannot be admitted |
| Named platform team owns base images | Base image CVEs have a destination |

If ownership coverage is below roughly 80 percent, stop here and fix it. Everything downstream produces tickets with no destination, and the programme will be judged on those tickets.

### Phase 1: SBOM generation and inventory only

Syft in the pipeline, Dependency-Track ingesting, no gates, no tickets.

Goal: complete inventory. The question to answer at the end is "which of our services include library X", and it should be answerable in minutes.

Exit criteria: every production deployable has a project, ingestion failures fail the pipeline, and a deliberately vulnerable positive-control component is correctly detected. That last check matters because a clean report and a broken purl look identical.

Duration realistically: months, not weeks, in a polyglot estate. SBOM quality varies sharply by ecosystem and the C and C++ services will take longer than the Node services.

### Phase 2: provenance and integrity gates

Cosign signing, SLSA attestation, verification at admission, digest-only deployment.

Turn on blocking gates for integrity failures only. Not for vulnerabilities yet. Integrity failures are unambiguous and low volume, which makes them the right place to establish that the gate is real and survivable.

Test the negative case: tamper with an artifact deliberately and confirm verification fails. An untested control is not a control.

### Phase 3: production visibility, read-only

Collectors deployed, exposure classified, ownership resolved. **No scoring, no tickets.**

Publish the joined view and let service teams look at it. This phase has real value on its own: "your service is internet-facing and you did not know" is a finding worth having before any risk model exists.

Exit criteria: exposure classification agrees with a manual review on a sample, and unknown exposure is reported as unknown rather than as internal.

### Phase 4: risk engine in shadow mode

Score everything, publish scores, create **no tickets**.

Run alongside the existing process for at least a full cycle. Compare the model's ordering against what analysts actually chose. Every disagreement is either a model defect or a process defect, and both are worth finding before the model has authority.

This is also where weight sensitivity gets measured. Perturb weights, count band changes, and decide whether the model is stable enough to drive SLAs.

Exit criteria: analysts agree with the ordering more often than they disagree, unknown-factor rates are understood, and thresholds are calibrated to actual closure capacity.

### Phase 5: remediation automation

Tickets for critical and high only. Aggregation on from day one. Renovate or Dependabot proposals, no auto-merge initially.

Exit criteria: closure requires all three evidence conditions, base image CVEs produce one platform ticket rather than hundreds, and the reopen rate is low.

### Phase 6: expand and tighten

Lower the ticket threshold as capacity allows. Enable auto-merge for the narrow safe case. Add the long tail hygiene backlog with automatic promotion.

---

## 3. Responsibility split

| Activity | Platform security | Service team | Platform or SRE | Business owner |
|---|---|---|---|---|
| Pipeline integration, signing, gates | Owns | Consumes | Supports | Informed |
| Dependency-Track operation and patching | Owns | Reads own portfolio | Hosts | Informed |
| SBOM accuracy for their ecosystem | Defines standards | Owns | Supports | No |
| Ownership and criticality data | Validates | Maintains labels | Enforces admission | **Sets criticality** |
| Risk weights and thresholds | Owns | Consulted | Consulted | **Accepts residual risk** |
| Reachability tooling | Owns selection | Validates verdicts | Supports | No |
| Remediation of their components | Supports | **Owns** | Owns base images | Informed |
| Risk acceptance | Recommends | Requests | No | **Approves** |
| Exception expiry review | Owns the calendar | Reviews | No | Re-approves |

Two lines carry the weight. The business owner sets criticality, because a team that can declare itself tier-4 can opt out of remediation. And the business owner accepts residual risk, because a security team accepting risk on behalf of the business is a governance failure that surfaces badly during an incident.

---

## 4. Integration security

The integration layer has more privilege than most of the applications it monitors. Treat it accordingly.

| Credential | Scope | Rotation |
|---|---|---|
| Layer 1 to Layer 2 API token | Single project, BOM upload only | Short-lived, federated where possible |
| Layer 4 to Layer 2 read token | Per team where possible, portfolio where unavoidable | 90 days or shorter |
| Layer 3 Kubernetes | get, list, watch. No write, no exec, no secrets | Bound service account |
| Layer 5 ticketing | Create and update in specific projects | 90 days |
| Layer 5 registry write | Never. Layer 5 opens PRs, it does not push images | Not applicable |

Network flows are explicit and minimal. Layer 3 needs the Kubernetes API. Layer 2 needs intel feeds, or an internal mirror in an air-gapped estate. Layer 4 needs Layer 2 and the evidence store. Nothing needs inbound from the internet.

**Patch the security tooling first.** Dependency-Track 5.0.0 through 5.2.2 accepted OIDC access tokens issued to other applications and logged the caller in as that user with that user's permissions ([GHSA-58v4-33qg-wxj8](https://offensive360.com/discoveries/ghsa-58v4-33qg-wxj8-dependency-track-oidc-login/)). A platform holding the full portfolio and the unpatched finding list is a higher value target than most of what it monitors. Its patch SLA is tighter, not looser.

---

## 5. Operating model

| Cadence | Activity | Participants |
|---|---|---|
| Daily | Critical queue review, KEV changes, untrusted artifacts | Security on call |
| Weekly | High queue, ageing tickets, suppression rule review | Security plus service reps |
| Monthly | Hygiene backlog per service, exception expiry | Service teams |
| Quarterly | Weight and threshold review, ownership coverage audit | Security, platform, business owners |
| Per engine version | Replay against current evidence, publish the score diff before cutover | Platform security |

The suppression review is the one that gets dropped and should not be. A vulnerability policy that auto-suppresses findings before analyst review is a machine making affect decisions unsupervised. Report suppressions per rule per week. A rule suppressing 4000 findings is either excellent or broken and you must know which.

---

## 6. Cost and capacity

Real costs, none measured here, all needing measurement in a prototype:

| Cost | Driver |
|---|---|
| Pipeline latency | Generation, signing, attestation, verification per build |
| Dependency-Track infrastructure | Project count times component count times retention |
| Evidence store | Findings times workloads times decision history |
| Collection load on Kubernetes API | Cluster count, pod count, resync interval |
| Commercial reachability licensing | Per developer or per repository, usually the largest line |
| Engineering to build and run Layer 4 | The core contribution has no vendor support |
| Analyst time | Should fall. That is the hypothesis, not a result |

The capacity constraint is the one to design around. If arrival rate at critical-and-high exceeds closure rate, the backlog grows without bound and the model has failed regardless of its accuracy. Tighten thresholds until the rates match, then have the business owner accept what falls below the line. That acceptance is a real decision and it should be recorded, not implied by a threshold nobody chose deliberately.

---

## 7. Metrics

| Metric | Why it matters |
|---|---|
| Time to verified deployment, not ticket close | The only honest remediation measure |
| Percentage of closures with all three evidence conditions | Measures whether verification is real |
| Production workloads with a valid owner | The bottleneck, usually |
| Findings with reachability evidence versus unknown | Measures whether the core contribution is actually working |
| Critical-and-high arrival rate versus closure rate | Whether the queue is survivable |
| Reopen rate | Whether closure means anything |
| Suppression count per rule | Whether auto-suppression is hiding risk |
| Intel mirror age | Whether clean means clean |

Vanity metrics to avoid: total findings, total tickets closed, mean CVSS of the backlog. All three move without any change in exposure.

---

## 8. Resistance you will meet

Named honestly, because the technical design is the easy half.

**"Another dashboard."** Correct, until it changes what lands in the queue. Phase 4 shadow mode exists to prove the ordering is better before asking anyone to trust it.

**"Your reachability tool says my code is fine and it is wrong."** Sometimes true. Publish the method and confidence per verdict, and provide a fast dispute path that records the dispute as evidence. A model that cannot be argued with will be ignored.

**"We are in a change freeze."** Legitimate. Need a documented emergency path with approval, or the SLA is a fiction.

**"This is the platform team's base image, not ours."** Correct, and the aggregation design handles it before the first shared CVE, or every service team learns to reassign tickets on sight.

**"We already bought a tool that does this."** Possibly. Section 3 of [08](08-comparative-analysis.md) lists when buying is the better answer. Being honest about that is more persuasive than claiming the design fits everyone.
