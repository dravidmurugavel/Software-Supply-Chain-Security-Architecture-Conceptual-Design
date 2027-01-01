# Layer 1: Development and CI/CD

**Purpose.** Produce component and integrity evidence that downstream layers can trust, at the only moment where that evidence can be bound to the artifact that will actually run.

**Status.** Proposed design. Commands below are illustrative and were not executed against a live pipeline.

---

## 1. Why this layer exists at all

Everything downstream is inference over evidence produced here. If the SBOM is wrong, Layer 2 matches against the wrong components. If the digest is not recorded, Layer 3 cannot join inventory to production. If provenance is not attested, Layer 4 has no basis for the provenance factor and T5 in the threat model is wide open.

The security engineering question for this layer is not "which scanner do we run". It is: **what can I assert about this artifact later, to someone who was not in the room, and have that assertion hold up.**

---

## 2. Step by step

### Step 1.1 Commit triggers the pipeline

A developer pushes to the repository. Jenkins starts a build.

The security note is about trust direction. A commit is untrusted input. It is not an authorization to spend credentials. The pipeline definition comes from a protected branch, not from the pull request being built, or a contributor can edit the pipeline that holds the registry password. This is the single most common CI misconfiguration I would look for in a real estate.

Enterprise consequence: pull requests from forks must not receive registry push credentials or signing identity. The SBOM for a fork PR is generated but unsigned, and Layer 4 treats it as untrusted rather than as equivalent to a protected-branch build.

### Step 1.2 Syft generates a CycloneDX SBOM

Illustrative:

```bash
# from the built image, which is what will actually run
syft scan "registry.example.internal/payments-api@sha256:<digest>" \
  -o cyclonedx-json=sbom.cdx.json

# from the source tree, which is what the developer declared
syft scan dir:. -o cyclonedx-json=sbom-source.cdx.json
```

CycloneDX JSON output is supported by [Syft](https://github.com/anchore/syft).

**Generate from the image, not only from the source tree.** These are different questions. The source tree tells you what was declared. The image tells you what shipped, including OS packages from the base image, which the source tree does not mention at all. A Node service with a clean `package-lock.json` can ship a Debian base with a vulnerable `openssl`. Scanning only the source misses it entirely.

My recommendation is both, with the image SBOM as the authoritative one for vulnerability matching and the source SBOM retained for developer-facing remediation, because the developer can change a manifest and cannot change a base image.

**Accuracy is a prerequisite, not a given.** Yu et al. (2024) found metadata-based generation producing incorrect dependency identification and version resolution. The practical rules that follow:

| Rule | Reason |
|---|---|
| Prefer lock files and installed artifacts over declared ranges | A declared range is a wish. A lock file is a decision |
| Fail the build if no lock file exists for an ecosystem that supports one | Otherwise the SBOM records a different resolution than the build used |
| Record the generator name and version in the SBOM | When findings look wrong, the first question is which generator produced it |
| Treat vendored and shaded code as a known blind spot | Repackaged classes may not appear as the original component at all |

That last row deserves emphasis for Java estates. A shaded jar that inlines a vulnerable library can produce an SBOM with no matching package URL, and Layer 2 will report clean. This is a false negative, not a false positive, and no amount of contextual prioritization fixes it.

### Step 1.3 SAST and SCA run in parallel

SonarQube, Checkmarx One and Snyk Open Source are illustrative choices, not mandates. The choice matters less than the output contract.

What Layer 4 needs from this step is not a severity list. It is a reachability verdict per finding, with a stated method and a confidence. Grgic et al. (2026) separates four things that get conflated:

| Level | Question answered | Strength of evidence |
|---|---|---|
| Structural dependency exposure | Is the component in the dependency graph | Weakest. This is all an SBOM gives you |
| Class or symbol presence | Is the affected class loaded or present in the artifact | Weak |
| Code reachability | Is there a call path from an entry point to the affected function | Strong |
| Taint path | Does attacker-controlled data reach the affected sink | Strongest |

Much tooling marketed as reachability sits at level two and is described as level three. When evaluating a tool for this layer, that is the question to ask, and the answer changes the weight you can honestly put on factor `D`.

The rubric in [07-risk-model.md](07-risk-model.md) maps these four levels to discrete scores rather than pretending reachability is boolean.

### Step 1.4 Build the image and publish to the registry

The output that matters is the **digest**, not the tag.

```
registry.example.internal/payments-api:v1.4.2      mutable, a pointer
registry.example.internal/payments-api@sha256:...  immutable, the artifact
```

Every downstream join uses the digest. Tags are for humans. If the cluster deploys by tag, T6 in the threat model is trivially exploitable and Layer 3's correlation is unreliable, because the thing running is not necessarily the thing scanned.

### Step 1.5 Cosign signature and SLSA provenance attestation

Illustrative:

```bash
cosign sign --key <signing-ref> \
  "registry.example.internal/payments-api@sha256:<digest>"

cosign attest --predicate provenance.json --type slsaprovenance \
  --key <signing-ref> \
  "registry.example.internal/payments-api@sha256:<digest>"

cosign attach sbom --sbom sbom.cdx.json \
  "registry.example.internal/payments-api@sha256:<digest>"
```

What each of these actually proves, stated precisely, because this is where writeups overclaim:

| Artifact | Proves | Does not prove |
|---|---|---|
| Image signature | The holder of the signing identity signed this digest | That the contents are safe, or that the signer was not compromised |
| SBOM signature | The SBOM is bound to that digest and was not altered after signing | That the SBOM was correct when generated |
| SLSA provenance | Which builder, which source revision, which inputs produced this digest | That the builder itself was trustworthy at that moment |
| Verification result | The signature chain validated against the configured trust root at verification time | Anything about the artifact's runtime behaviour |

The distinction in row two is the one that matters for this design. A signed wrong SBOM passes every integrity check and produces wrong findings. Integrity and accuracy are separate properties and the architecture needs both.

### Step 1.6 Verification and gate decision

Verification runs before anything is forwarded. The gate policy for an enterprise:

| Condition | Action | Reasoning |
|---|---|---|
| Provenance verification fails | **Block** | The artifact is not attributable to your pipeline. This is T5 |
| SBOM signature invalid or absent on a protected branch | **Block** | Downstream evidence would be untrustworthy |
| SBOM generation failed or produced zero components | **Block** | A zero-component SBOM is a broken generator, not a clean application |
| KEV-listed finding, confirmed reachable | **Block** | Exploitation is already happening. Ship it and you are choosing to be exposed |
| Critical or high with confirmed reachability | Warn, require acknowledgement | Blocking everything trains people to bypass the gate |
| Anything without reachability evidence | Warn, record uncertainty | Do not block on a signal you cannot trust yet |
| Unsigned fork PR build | Allow, mark untrusted | Contributors must not receive signing identity |

The row about zero components is not hypothetical. Default configurations of composition tooling routinely produce empty or near-empty inventories for some ecosystems, and an empty SBOM looks identical to a clean application in every dashboard downstream.

The CEL policy engine in Layer 2 feeds gate decisions back to Jenkins, so organizational policy is enforced at the same point as integrity verification.

---

## 3. Outputs and handoff contract

| Output | Destination | Contract |
|---|---|---|
| CycloneDX SBOM, image-derived | Layer 2 | Must carry the image digest and generator identity |
| CycloneDX SBOM, source-derived | Layer 2, separate project version | Retained for developer remediation, not for exposure scoring |
| Reachability findings | Layer 4 | Per finding: method, level, confidence, timestamp |
| Image digest | Layer 2, 3, 4 | The primary join key across the whole architecture |
| Signature and attestation references | Layer 4 | Verification outcome, not just the existence of a signature |
| Verification result | Layer 4 | Pass, fail, or inconclusive, with the trust root used |

The full normalized record is in [../architecture/evidence-contract.md](../architecture/evidence-contract.md).

One rule I would enforce hard: **verification results go to Layer 4, not only to Layer 2.** Dependency-Track can tell you a signature exists. It cannot tell you whether that signature matters in the context of a specific deployment. The pass or fail judgement is a scoring input, not an inventory attribute.

---

## 4. Failure modes

| Failure | What it looks like downstream | Control |
|---|---|---|
| SBOM drift, generated before a late build step | Findings reference components not in the shipped image | Generate from the final image, after all build steps |
| Tag mutation | Layer 3 joins to the wrong artifact | Digest-only deployment and digest-only joins |
| Base image not scanned | OS package CVEs invisible | Image-derived SBOM mandatory |
| Shaded or vendored dependency | False negative, clean report | Known gap. Add class-level scanning where the ecosystem allows |
| Build cache poisoning | Attestation is valid, contents are hostile | Isolated caches per trust level, no cache sharing with fork builds |
| Jenkins plugin compromise | Registry credentials exfiltrated | Plugin pinning and review. Largely out of scope, named as gap T8 |
| Over-broad CI credentials | Any job can push any image | Per-project scoped credentials, short-lived OIDC federation over static keys |
| Gate bypass without record | Unscanned artifact in production | Break-glass path that is logged, time-limited, and marks the artifact untrusted |
| Empty SBOM read as clean | Silent false negative estate-wide | Block on zero components |

The break-glass row is the one enterprises get wrong. If the only way to ship during an incident is to disable the gate, people will disable the gate and not tell you. Give them a documented path that produces an untrusted flag in Layer 4 instead, so the risk is visible rather than hidden.

---

## 5. Enterprise considerations

**Monorepos.** One commit can affect forty services. Generating one SBOM for the repository is useless, because Layer 3 joins per workload. Generate per buildable target, and make the project identifier in Layer 2 match the deployable unit, not the repository.

**Polyglot estates.** SBOM quality varies sharply by ecosystem. Ecosystems with lock files and real package metadata produce good inventories. C and C++ with vendored dependencies produce poor ones. Publish per-ecosystem confidence and let Layer 4 use it, rather than presenting a uniform trust level the evidence does not support.

**Shared base images.** One platform team owns the base image, two hundred services inherit it. A single base CVE becomes two hundred findings. Layer 5 aggregates these into one platform ticket rather than two hundred team tickets, or the process destroys itself on the first base image CVE. This is a Layer 5 requirement that originates here, in how the SBOM records the base image relationship.

**Pipeline throughput.** Adding generation, signing, attestation and verification to every build has a cost. Measure it before mandating it, and consider generating full SBOMs on merge to main while pull requests get a faster incremental path. The security tradeoff is that PR findings are less complete, which is acceptable if merge is gated properly.

**Air-gapped and regulated estates.** External intel and some tooling cannot be reached. Layer 1 still works, but Layer 2's freshness degrades, and Layer 4 must know that rather than assuming a clean mirror.

---

## 6. What I would verify first in a prototype

In order, because each one invalidates the ones after it:

1. Does the image-derived SBOM contain the base image OS packages. If not, everything downstream is incomplete.
2. Does the digest recorded at build time match the digest the cluster actually pulled. If not, the central join is broken.
3. Does the reachability tool distinguish class presence from call path reachability. If not, factor `D` is not measuring what the model claims.
4. Does provenance verification actually fail on a deliberately tampered artifact. A control nobody has tested negatively is not a control.
