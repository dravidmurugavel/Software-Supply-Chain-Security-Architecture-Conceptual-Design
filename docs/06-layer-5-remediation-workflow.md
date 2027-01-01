# Layer 5: Remediation Workflow

**Purpose.** Convert a prioritized decision into a verified change in production, and record the outcome durably.

**Status.** Proposed design.

---

## 1. The distinction this layer has to enforce

A closed ticket is not a fixed vulnerability.

The gap between those two is where most vulnerability management programmes quietly fail. The common shapes of that gap:

| Looks like | Actually is |
|---|---|
| Ticket closed, PR merged | Fix is in main, not deployed |
| PR merged, image rebuilt | New image built, old digest still running |
| New image deployed to staging | Production unchanged |
| SBOM regenerated, finding gone | Generator changed, component did not |
| VEX marked not affected | Suppressed, not fixed |
| Dependency updated | Updated to a version that still has the flaw |

Every row is a real pattern and every one produces a green dashboard over an unchanged exposure. The design rule for this layer is: **closure requires evidence from Layer 3, not from Layer 1 or Layer 2.** The fix is only real when the running digest changed and the finding is gone from the inventory of that running digest.

---

## 2. Step by step

### Step 5.1 Ticket creation and routing

Trigger: Layer 4 emits a decision at or above the action threshold, or an override fires.

Ticket payload, minimum:

| Field | Why it is required |
|---|---|
| Vulnerability id and aliases | The engineer will search by GHSA, not by CVE |
| Component purl and installed version | Tells them what to change |
| Fixed version, if one exists | The single most useful field. Its absence changes the whole workflow |
| Image digest and workload identity | Which deployment is affected, not just which repo |
| Score, band, confidence, factors with sources | Answers "why is this critical" without a meeting |
| Owner team from the registry | Routing |
| Reachability evidence and method | Lets the engineer verify rather than trust |
| Recommended action | Update, mitigate, or accept |
| SLA due date | Sets expectation |
| Link to the evidence record | Audit trail |

Routing goes to the registry owner. If the registry has no owner, the ticket goes to the platform team as an orphan escalation, because a ticket with no destination is worse than no ticket: it creates the appearance of coverage.

### Step 5.2 Deduplication and aggregation

This is where the workflow survives or dies at enterprise scale.

Fingerprint on: vulnerability id, component purl, service id. Not on workload, or a service running in six namespaces produces six tickets for one fix.

Aggregation rules:

| Situation | Ticket shape |
|---|---|
| One CVE, one component, one service | One ticket |
| One CVE, one component, base image shared by 200 services | **One platform ticket**, linked to 200 affected services |
| One CVE, three components in one service | One ticket listing three components |
| One service, forty findings | One service hygiene ticket plus individual tickets only for high and critical |

The base image row is the most important line in this file. Without it, the first shared base image CVE generates two hundred tickets, every service team correctly reassigns it to the platform team, and the process discredits itself in a single afternoon.

### Step 5.3 Automated update proposal

Renovate or Dependabot opens a pull request.

Where this works well: a direct dependency with a published fix and a compatible version bump. That is a meaningful fraction of findings and automating it is genuinely valuable.

Where it does not work, and the design says so:

| Case | Why automation fails | Required path |
|---|---|---|
| Transitive dependency | No manifest line to edit | Override, resolution pin, or upstream parent update |
| No fixed version available | Nothing to update to | Compensating control, step 5.6 |
| Major version bump | Breaking changes | Human-led upgrade project |
| Base image | Owned by another team | Platform ticket, not a service PR |
| OS package in a distroless image | No package manager at runtime | Rebuild on a patched base |
| Abandoned upstream | No fix will ever come | Replace the component, or accept and document |

Auto-merge policy: allow only for patch-level bumps with green tests, no reachability confirmation, and non-tier-1 services. Everything else needs a human. Auto-merging a minor bump into a tier-1 payment service to close a vulnerability ticket is how you convert a security problem into an availability incident.

### Step 5.4 Re-enter Layer 1

The pull request goes through the same pipeline as any change: tests, SAST and SCA, new SBOM, rebuild, sign, attest, verify.

No shortcuts. A remediation build that skips attestation produces an artifact Layer 4 must flag as untrusted, which means the fix creates a new finding. The pipeline is not a place to make exceptions for security work.

### Step 5.5 Deploy and verify closure

Closure evidence, all three required:

1. **Component changed.** The new SBOM for the new digest shows the fixed version, or the component absent.
2. **Finding gone.** Layer 2 no longer reports the vulnerability for that project version.
3. **Running digest changed.** Layer 3 confirms the workload's `imageID` is the new digest.

Condition three is the one that gets skipped and it is the one that matters. Without it you have verified that a fix exists, not that it is in production.

Partial rollout is a real state and needs its own handling: if eight of ten replicas run the new digest, the finding is partially remediated and the ticket stays open with the remaining workloads listed. A percentage is more honest than a boolean.

### Step 5.6 When there is no fix

Common, and it needs a defined path. Compensating controls, in rough order of preference:

| Control | Applies when | Evidence to record |
|---|---|---|
| Disable the affected feature or code path | Feature is optional | Config change, and a reachability re-run showing the path gone |
| Restrict network exposure | Service does not need to be public | NetworkPolicy or Ingress change, Layer 3 re-observation |
| Virtual patch at the edge | Attack signature is identifiable | WAF rule id and coverage |
| Remove the component | Unused dependency | New SBOM without it |
| Isolate the workload | Legacy, cannot change | Segmentation evidence |
| Documented risk acceptance | None of the above is feasible | Named acceptor, expiry, review date |

A compensating control changes the **inputs**, not the score directly. Restricting exposure lowers factor `A` because Layer 3 observes a different exposure. That is the correct mechanism: the model re-scores from changed evidence rather than being told to relax. A "mitigated" flag that subtracts points is a bypass mechanism with a friendly name.

### Step 5.7 Write back

Two destinations, both required:

- **Ticket:** closed with the closure evidence attached, or updated with partial state.
- **Layer 2:** analysis history and VEX updated to `RESOLVED` for the specific affected component.

Component-scoped VEX matters here. From 5.1.0, exports reference the affected components and carry their identities ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)). Writing a project-scoped resolution for a three-component finding would mark two unfixed components as resolved. That is a false negative created by the remediation process itself.

### Step 5.8 Medium and low findings

The long tail is where the volume is, and it gets an explicit policy:

- No individual tickets. The volume would destroy the queue.
- Aggregate per service into a hygiene backlog, reviewed on a fixed cadence.
- Batch into scheduled dependency maintenance rather than one PR per finding.
- **Re-score automatically on any input change.** A low finding becomes high the moment its workload gets an Ingress, and that promotion happens without a human re-reading anything.

That last bullet is the real value of the architecture for the long tail. The finding was correctly deprioritized when it was internal. It becomes urgent when someone exposes the service, and the system notices because Layer 3 changed, not because anyone remembered to look.

---

## 3. SLA proposal

Unvalidated, and tuned to capacity rather than to aspiration.

| Priority | Acknowledge | Remediate or mitigate | Escalation |
|---|---|---|---|
| Critical, KEV, deployed | 4 hours | 7 days | Daily until closed |
| Critical, other | 1 day | 14 days | Weekly |
| High | 3 days | 30 days | Weekly |
| Medium | Next hygiene cycle | 90 days | Monthly aggregate |
| Low | None | Best effort | None |
| Untrusted provenance | 4 hours | Integrity investigation | Immediate |

For context on why KEV drives deadlines rather than severity: CISA's binding directive for US federal agencies ties remediation deadlines to catalog membership, and the EU Cyber Resilience Act puts actively exploited vulnerabilities on their own reporting clock ([5.1 release](https://dependencytrack.org/news/dependency-track-5-1/)). If the enterprise operates in either jurisdiction, the SLA is not a free choice.

---

## 4. Failure modes

| Failure | Effect | Control |
|---|---|---|
| Ticket storm on a base image CVE | Process loses credibility immediately | Aggregate by root cause, step 5.2 |
| Closure without deployment verification | Green dashboard, unchanged exposure | Require Layer 3 digest evidence |
| Duplicate tickets across namespaces | Inflated volume, engineer fatigue | Fingerprint on service, not workload |
| Auto-merge breaks production | Security work causes an outage | Restrictive auto-merge policy |
| No fix available, no path defined | Ticket sits open forever | Compensating control menu plus acceptance with expiry |
| Risk acceptance never expires | Permanent silent exception | Mandatory expiry and named acceptor |
| Reopen loop | Same ticket cycles open and closed | Closure requires all three evidence conditions |
| Project-scoped VEX write-back | Unfixed components marked resolved | Component-scoped only |
| Orphan ticket routed to a dead queue | Appears covered, is not | Registry validation, orphan escalation |
| Change freeze blocks a critical fix | SLA missed for a legitimate reason | Documented emergency change path with approval |

---

## 5. Enterprise considerations

**Change management.** Tier-1 services have change advisory boards, freeze windows and canary requirements. The workflow integrates with those rather than pretending they do not exist. A design that assumes an engineer can merge and deploy a critical fix in an afternoon has not met a regulated enterprise.

**Capacity is the real constraint.** If the model produces 400 high-and-critical findings and the organization closes 15 per week, the backlog is 27 weeks deep on day one. The correct response is to tighten thresholds until the queue matches capacity, not to exhort teams to go faster. A prioritization model that ignores capacity is a wish.

**Developer experience.** Every ticket arrives with the fixed version, the file to change, and the reason it matters. A ticket that says "CVE-2024-XXXX, critical, please remediate" generates a conversation, and multiplied by four hundred it generates a full time job nobody was hired for.

**Metrics that mean something.** Time to verified deployment rather than time to ticket close. Percentage of closures with all three evidence conditions. Reopen rate. Percentage of production workloads with a valid owner. Percentage of findings with reachability evidence rather than unknown. Those tell you whether the system works. Raw finding counts tell you whether the scanner ran.

---

## 6. What I would verify first in a prototype

1. Does a merged fix with no deployment leave the ticket open. Test it deliberately, because this is the failure the layer exists to prevent.
2. Does one base image CVE across many services produce one platform ticket. If not, the workflow is unusable at scale.
3. Does a low finding promote itself when the workload gains an Ingress, with no human action. That is the strongest single demonstration of the whole architecture's value.
4. Does closing one of three affected components leave the other two open. Component-scoped VEX or it is wrong.
