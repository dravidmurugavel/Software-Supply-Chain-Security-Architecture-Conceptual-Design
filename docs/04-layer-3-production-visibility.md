# Layer 3: Production Visibility

**Purpose.** Answer four questions the inventory cannot: is it running, is it exposed, who owns it, and how much does it matter.

**Status.** Proposed design. No collectors were deployed.

---

## 1. Why the inventory cannot answer these

An SBOM is a statement about an artifact. It is true whether that artifact runs in production, sits in a registry untouched for two years, or exists only on a branch nobody merged. Dependency-Track will report the same findings for all three.

That is not a defect. It is the correct behaviour for a system of record. But it means the sentence "we have 4,200 critical findings" is not a risk statement. It is an inventory statement. Converting one into the other requires this layer.

The four questions, and why each changes the answer:

| Question | If yes | If no |
|---|---|---|
| Deployed? | The flaw exists somewhere reachable in principle | It is a backlog item, not an exposure |
| Exposed? | An attacker can plausibly reach the entry point | Attack requires prior access, which changes the whole scenario |
| Owned? | A ticket has a destination | The finding will never be fixed regardless of its score |
| Critical? | Downtime or breach has business consequence | Remediation can be scheduled rather than urgent |

Ownership is the one engineers forget and the one that most often kills a programme. A perfectly scored finding with no owner has an expected time to remediation of infinity.

---

## 2. Step by step

### Step 3.1 Enumerate workloads and record digests

Read from the Kubernetes API: Deployments, StatefulSets, DaemonSets, Jobs, CronJobs. For each, record every container including init containers and sidecars.

The field that matters:

```
status.containerStatuses[].imageID   -> the digest actually pulled and running
spec.containers[].image              -> what was requested, possibly a mutable tag
```

**Use `imageID`, not `image`.** The requested image is an intention. The running image ID is a fact. If a tag was mutated between admission and pull, these differ, and only one of them describes what is executing. This is also how T6 in the threat model gets detected rather than assumed away.

Init containers and sidecars are routinely missed. A vulnerable library in an injected sidecar belongs to the platform team, not the application team, and if you only scan the main container you will never find it and will never route it correctly.

### Step 3.2 Determine exposure

Exposure is not a boolean. Classification ladder, highest first:

| Level | Condition | Score for factor A |
|---|---|---|
| Internet-facing, unauthenticated | Ingress or LoadBalancer reachable from outside, no auth at the edge | 100 |
| Internet-facing, authenticated | Public but behind authentication | 75 |
| Internal, cross-namespace | Reachable from other teams' workloads | 50 |
| Cluster-internal only | Service reachable only within its namespace | 25 |
| No service exposure | Batch job, worker, no inbound path | 0 |
| Unknown | Collector cannot determine | Uncertainty, not 0 |

Evidence sources: Service type, Ingress and Gateway resources, NetworkPolicy, cloud load balancer configuration, and ideally an external reachability check.

The reason for the authenticated tier: authentication reduces the attacker population but does not eliminate the flaw. An authenticated RCE is still an RCE for every authenticated user, and in a multi-tenant product that is a large population. Calling it "not exposed" is wrong.

The reason for the unknown tier: a collector that cannot see the Ingress resource because of RBAC scope will otherwise report no exposure. That is the most dangerous possible default, because it converts a visibility gap into a safety claim.

### Step 3.3 Collect runtime activity

Static configuration says what could be reached. Runtime telemetry says what is.

Sources: eBPF-based observation, Falco, Cilium flow logs, or service mesh telemetry. What Layer 4 needs is not raw traces but a small set of derived facts:

| Fact | Why it matters |
|---|---|
| Process started, and when | Confirms the workload is live rather than a stale replica |
| Outbound connections observed | A component that never makes network calls is less likely to be on an active path |
| Loaded modules or libraries where observable | Strongest available evidence that the affected code is actually present in memory |
| Last observed activity timestamp | Feeds evidence freshness in Layer 4 |

The loaded-module row is the interesting one and the hardest to get. Where it is available it substantially strengthens factor `D`, because it moves the evidence from "the class is in the jar" to "the class is loaded in a running process". That is the distinction Grgic et al. (2026) draws between class presence and reachability.

Be honest about coverage. Runtime agents are frequently absent on exactly the hosts that matter most, and absence of telemetry must be reported as unknown rather than as no activity.

### Step 3.4 Resolve ownership and business criticality

Both come from a governed registry, not from workload labels alone.

Contract:

```yaml
# required on every workload, validated at admission
metadata:
  labels:
    app.example.internal/service-id: "payments-api"     # join key to CMDB
    app.example.internal/owner-team: "payments-platform"
    app.example.internal/criticality: "tier-1"
```

The label is a **claim**. The CMDB is the **authority**. Layer 4 uses the CMDB value and records a disagreement when the label differs, because a disagreement is either a stale label or someone lowering their own priority. Both are worth knowing.

Criticality tiers:

| Tier | Definition | Score for B |
|---|---|---|
| tier-1 | Revenue path, regulated data, or safety impact | 100 |
| tier-2 | Customer-facing, non-transactional | 70 |
| tier-3 | Internal business tooling | 40 |
| tier-4 | Development, test, experiments | 10 |
| unset | No registry entry | Uncertainty plus an orphan escalation |

Who sets criticality is a governance question, not a technical one, and it must not be the team that owns the service. If a team can declare itself tier-4, it can opt out of remediation. Business criticality is set by the business owner of the service and reviewed on a cadence.

Orphan handling: a workload with no registry entry gets an escalation to the platform team, not a low score. An unowned production workload is itself a finding.

### Step 3.5 Correlate with the inventory

Join keys, in order of trustworthiness:

| Key | Trust | Note |
|---|---|---|
| Image digest | High | Immutable, cryptographically identifies the artifact |
| Project identifier plus version | Medium | Depends on naming discipline in Layer 1 |
| Service name or label | Low | Human-assigned, mutable, collides across namespaces |
| Repository URL | Low | One repo can produce many deployables |

**The digest is the only join I would build the architecture on.** Everything else is a fallback used when the digest is unavailable, and every fallback join is recorded with reduced confidence.

The **correlation engine in Layer 4 owns all joins**. Layer 3 emits observations keyed by digest and workload identity. It does not decide which project they belong to. That keeps join logic in one place, which matters enormously when a join is wrong and someone has to explain why a finding was routed to the wrong team.

---

## 3. Outputs and handoff contract

Layer 3 emits, per workload per collection cycle:

| Field | Purpose |
|---|---|
| Workload identity: cluster, namespace, kind, name | Locates the thing |
| Running image digests, all containers | The join key |
| Exposure level plus the evidence used | Factor `A` |
| Runtime activity facts and last-seen timestamp | Supports factor `D`, feeds freshness |
| Service id, owner team, criticality, source of each | Factor `B`, ticket routing |
| Collector coverage and gaps | Confidence, and the unknown flag |
| Observation timestamp | Freshness |

Schema in [../architecture/evidence-contract.md](../architecture/evidence-contract.md).

Note what is **not** in this list: a risk score, a priority, or a remediation recommendation. Layer 3 reports observations. The moment a collector starts assigning priority, you have two scoring engines and no way to reconcile them.

---

## 4. Failure modes

| Failure | Effect | Control |
|---|---|---|
| Join on tag not digest | Findings attributed to the wrong artifact | Digest-only joins, fallback flagged |
| Sidecars and init containers ignored | Whole classes of findings invisible | Enumerate every container in the pod spec |
| Stale replica set counted as live | Overstated exposure | Cross-check with runtime last-seen |
| RBAC too narrow to read Ingress | Exposure reported as none | Explicit unknown, never a default of internal |
| No runtime agent on a node | No activity read as no risk | Report coverage per cluster, propagate as uncertainty |
| Criticality label editable by the owning team | Self-service deprioritization | CMDB authoritative, log disagreements |
| Orphan workload | Finding has no destination | Escalate as its own finding |
| Ephemeral jobs missed by periodic collection | Batch workloads never scored | Watch API rather than polling alone |
| Multi-cluster with inconsistent collectors | Same service scored differently per cluster | Coverage manifest per cluster, refuse to score blind |
| Telemetry contains sensitive payloads | The security system becomes a data leak | Collect metadata only, no request bodies |

The last row is worth stating plainly. Runtime observability tooling can capture request contents, headers and tokens. A security pipeline that hoovers those into a correlation database has created a new breach surface with excellent search functionality. Collect metadata, not payloads.

---

## 5. Enterprise considerations

**Scale.** A large estate is dozens of clusters and tens of thousands of pods. Full inventory collection on a short interval is expensive against the API server. Use watch streams, resync periodically, and treat the collection interval as a freshness parameter Layer 4 knows about rather than a hidden implementation detail.

**Read-only, everywhere.** Layer 3 needs `get`, `list`, `watch` and nothing else. No write, no exec, no secret reads. A collector with cluster-admin is a lateral movement path from the security tooling into every workload, which is precisely the inversion the OIDC issue in Layer 2 illustrates.

**Non-Kubernetes estates.** The design assumes Kubernetes as the primary runtime. Most enterprises also have VMs, serverless functions, and something older that nobody wants to discuss. The layer's contract is source-agnostic: digest, exposure, owner, criticality. Only the collectors change. Where a collector cannot exist, say so and mark the workload unknown rather than excluding it, because exclusion silently shrinks the denominator.

**Freshness as a first class value.** Every observation carries a timestamp. A finding scored against three week old deployment data is a different quality of assertion than one scored against data from a minute ago, and Layer 4 must be able to tell the difference. This is the mechanism that stops stale evidence producing false calm.

---

## 6. What I would verify first in a prototype

1. Does the running `imageID` match the digest Layer 1 recorded. If not, nothing else in the architecture joins correctly.
2. Can the collector see Ingress and NetworkPolicy with its actual RBAC. If not, exposure is guesswork.
3. What percentage of production workloads have a registry entry with an owner. In most enterprises this number is the real bottleneck, and it is a spreadsheet problem, not a Kubernetes problem.
4. Does an unlabelled workload produce an escalation rather than a low score. Test the negative case deliberately.
