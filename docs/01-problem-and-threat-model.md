# Problem and Threat Model

Before designing anything I want two things written down: what breaks if we do nothing, and who we are defending against. Architecture without a threat model is a diagram of tools.

---

## 1. The failure mode we are fixing

Enterprise software is assembled, not written. Open source libraries, third party packages, container base images, build plugins. That is faster than building everything and it moves the risk somewhere the developer does not look: transitive dependencies, package integrity, and the build system itself.

The tooling response has been composition analysis. Produce an SBOM, match it against vulnerability intelligence, sort by CVSS, work down the list. It is a reasonable first move and it fails at scale for a specific reason.

**Severity describes potential damage. It says nothing about reachability, deployment or exposure.**

The motivating example:

| Finding | CVSS | Affected function | Real urgency |
|---|---|---|---|
| A | 9.8, critical | Absent, unreachable, or isolated from production | Low. No immediate operational remediation |
| B | 5.3, medium | Reachable through an internet-facing application | High. Urgent |

Sorting by severity puts A above B. That ordering is wrong, and it is wrong in the direction that costs money, because the queue is finite and every hour spent on A is an hour not spent on B.

At small scale a competent analyst corrects this by hand. At enterprise scale the correction does not happen, for organizational reasons rather than technical ones:

- The analyst triaging the finding does not know whether the service is internet-facing, and finding out takes twenty minutes of asking around.
- The service owner is not recorded anywhere reliable, so the ticket lands in a queue nobody reads.
- Reachability requires reading code in a language the analyst does not work in.
- Multiply by several thousand open findings and the correction gets skipped, and severity becomes the ordering by default.

The problem is not that severity is a bad metric. It is that the context needed to override severity lives in four different systems owned by four different teams, and no one has joined them.

---

## 2. What the existing pieces do and do not settle

| Capability | Provided by | Settles | Does not settle |
|---|---|---|---|
| Component inventory | CycloneDX SBOM, Syft | What is in the artifact | Whether the artifact runs anywhere |
| Vulnerability matching | Dependency-Track | Which components have known flaws | Whether the flawed code executes |
| Exploit prediction | EPSS | Probability of exploitation in the wild, for CVEs | Whether your instance is reachable |
| Known exploitation | KEV catalogs | That someone is already exploiting it | Whether you are exposed to it |
| Affect verdicts | VEX | Recorded human or tool judgement | Whether the judgement is still current |
| Build integrity | Cosign, SLSA, in-toto | That the artifact came from your pipeline | That the artifact is safe |
| Deployment truth | Kubernetes API | What is running now | Which component inside it is flawed |

Every row has a gap in the right hand column, and the gaps are all closed by information from a different row. That is the argument for a correlation layer. Not a new scanner. A join.

---

## 3. Assets

What we are protecting, in priority order for a typical enterprise:

1. **Production integrity.** The artifact running in production is the one the pipeline built, unmodified.
2. **Customer and regulated data.** Reachable vulnerable code is a path to it.
3. **Build system credentials.** The pipeline can push to the registry and deploy. Compromise here is compromise of everything downstream.
4. **Availability of the remediation process itself.** If the triage queue is unusable, the organization is functionally blind even with perfect telemetry.
5. **Audit evidence.** Being able to prove what was known, when, and what was decided. A compliance obligation, not a nicety.

Item 4 is a real asset. A design that produces ten thousand accurate findings has destroyed item 4 and made the organization less secure in practice.

---

## 4. Trust boundaries

```
[developer laptop] --untrusted input--> [git] --> [CI runner] --> [registry] --> [cluster]
                                                      |               |             |
                                            [plugin supply chain] [creds]    [runtime]
                                                      |
                                              [external intel: NVD, EPSS, KEV, OSV]
                                                      |
                                              [Dependency-Track] <-- [SSO / IdP]
```

Crossings that matter:

| Boundary | Why it is a boundary |
|---|---|
| Developer to git | Source is untrusted until reviewed. A commit is an input, not an authorization |
| CI runner to registry | The runner holds push credentials. The highest value target in the diagram |
| Registry to cluster | The cluster trusts a digest. If tags are used instead, that trust is misplaced |
| External intel to Dependency-Track | Feeds are external data. Malformed or hostile feed content is an input validation problem |
| IdP to Dependency-Track | Authentication. See section 6 |
| Production metadata to the framework | Deployment metadata is often writable by application teams, which makes it a scoring input an attacker or a lazy team can influence |

That last one is under-discussed in supply chain writing. If a Kubernetes label determines business criticality, and the application team can edit that label, then the application team can lower its own remediation priority. Mostly not malice, mostly people trying to make their queue smaller. Either way the design treats ownership and criticality as claims from a governed registry, not as free text from the workload.

---

## 5. Adversary scenarios and layer coverage

Realistic scenarios, with honest coverage. "Partial" means the design surfaces evidence but does not prevent the attack.

| # | Scenario | Detecting layer | Coverage | Residual gap |
|---|---|---|---|---|
| T1 | Known vulnerable transitive dependency ships to production | 2 then 4 | Good | Depends on SBOM completeness and intel freshness |
| T2 | Typosquat or dependency confusion package pulled at build | 1, 2 | Partial | Needs a provenance or allowlist policy, not just CVE matching. A brand new malicious package has no CVE |
| T3 | Maintainer account takeover, malicious version published | 1, 2 | Partial | Signature verifies publisher identity, not publisher intent. Version pinning and update review are the real controls |
| T4 | Slow multi-year maintainer compromise | none reliably | Weak | No layer here detects a patient social engineering campaign |
| T5 | Build system compromise, artifact altered post-build | 1 | Partial | SLSA provenance plus digest pinning is the strongest control in the design. Requires the signing identity itself to be uncompromised |
| T6 | Registry tag mutation, cluster pulls a different image under the same tag | 1, 3 | Good | Only if the cluster deploys by digest. Tag-based deployment defeats this entirely |
| T7 | Forged or stale SBOM submitted to hide a component | 1, 4 | Partial | Signed SBOM binds it to the build. A correctly signed SBOM that was wrong at generation time still passes. Yu et al. (2024) is the reason |
| T8 | Compromised CI plugin exfiltrates registry credentials | 1 | Weak | Pipeline plugin supply chain is largely out of scope. Named as a gap |
| T9 | Attack against Dependency-Track itself | 2 | Depends on version | See section 6 |
| T10 | Scoring manipulation via editable criticality or ownership labels | 3, 4 | Partial | Needs a governed source of truth and change auditing on those fields |
| T11 | Vulnerable component present but unreachable, flooding the queue | 4 | Good | The design's main purpose. Accuracy depends entirely on reachability quality |
| T12 | Zero day in first party code | none | Out of scope | SAST is not this architecture's job |

Honest summary: strong on known-vulnerability prioritization and artifact integrity, moderate on package substitution, weak on patient maintainer compromise and CI plugin compromise. Claiming otherwise would be the easiest thing in the paper to attack.

---

## 6. The platform is in the supply chain

Dependency-Track versions 5.0.0 through 5.2.2, and everything before 4.14.8, accepted an OIDC access token that the identity provider had issued to a different application, and logged the caller in as that user with that user's teams and permissions. Fixed in 5.2.3 and 4.14.8, which require a valid ID token issued to the configured client and make `dt.oidc.client-id` mandatory when OIDC is enabled ([GHSA-58v4-33qg-wxj8](https://offensive360.com/discoveries/ghsa-58v4-33qg-wxj8-dependency-track-oidc-login/)).

For an enterprise this is not a footnote. Dependency-Track holds the full component inventory of every project, the findings, the suppression history, and in this design the API surface that drives remediation. An authentication bypass into it hands over the map of everything you run and everything you have not fixed.

Three consequences for the design:

1. The version pin is load-bearing.
2. Layer 2 needs its own patch SLA, tighter than the applications it monitors, because it is a higher value target than most of them.
3. The API tokens Layer 4 and Layer 5 use are privileged credentials. Scope them per team, rotate them, and never let a CI job hold a token that can read the whole portfolio.

---

## 7. Non-goals

Stated explicitly so the design is not assessed against things it never attempted.

- Not a SAST or DAST replacement. First party code flaws are out of scope.
- Not a runtime protection control. Nothing here blocks an exploit in progress.
- Not a secrets scanner, although the pipeline is the natural place to add one.
- Not a licence compliance platform, although the same SBOM serves it.
- Not an SBOM generator. Syft does that and the design does not improve on it.
- Not a claim of measured improvement. See [10-limitations-and-validation.md](10-limitations-and-validation.md).

---

## 8. Assumptions the design depends on

Every one of these is a place the architecture can fail without any component being broken.

| # | Assumption | If it fails |
|---|---|---|
| A1 | SBOM generation is accurate for the ecosystem in use | Findings are wrong at the source. Yu et al. (2024) documents this happening |
| A2 | Reachability analysis is available and trustworthy | Factor `D` becomes guesswork and the core contribution collapses |
| A3 | Workloads deploy by immutable digest | The join between inventory and production is unreliable |
| A4 | Ownership and criticality exist in a governed registry | Tickets have no destination and scoring is manipulable |
| A5 | Vulnerability intel mirrors are current | Fresh CVEs are invisible. Air-gapped estates are the hard case |
| A6 | EPSS coverage is understood to be CVE-only | Non-CVE findings must be treated as uncertainty, not zero |
| A7 | Runtime telemetry coverage is known per cluster | Absence of telemetry gets read as absence of activity |
| A8 | Teams have capacity to absorb the prioritized queue | Thresholds are wrong regardless of how good the model is |

A2 and A4 are the two I would test first in any prototype. They are the least technical and the most likely to be the reason a real deployment stalls.
