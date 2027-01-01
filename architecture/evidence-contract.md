# Evidence Contract

The normalized record every layer emits and Layer 4 consumes. This is the actual interface between the layers. Everything else in the architecture is an implementation detail behind it.

**Status.** Proposed schema. Not implemented, not versioned in code, no validator written.

---

## 1. Design rules

Six rules, in priority order. Breaking any of them produces a system that fails silently.

1. **Absence is explicit.** A missing value is `"unknown"`, never an implicit zero, null-with-default, or omitted key. This is the rule that stops missing evidence reading as safety.
2. **Every value carries provenance.** Source, method, timestamp, confidence. A number without provenance cannot be defended in a review.
3. **Digest is the primary join key.** Not tag, not name, not repository.
4. **Immutable evidence and mutable evidence are different types.** An SBOM bound to a digest never expires. A deployment observation expires in hours. One retention policy for both is a bug.
5. **One record per observation, not per conclusion.** Layers 1 to 3 emit observations. Only Layer 4 emits decisions.
6. **Schema version on every record.** A consumer must be able to reject a version it does not understand rather than misread it.

---

## 2. Identifiers

| Identifier | Form | Used for |
|---|---|---|
| `component_purl` | Package URL, canonical | Component identity across SBOM and findings |
| `image_digest` | `sha256:<64 hex>` | The primary join between inventory and production |
| `project_id` | Dependency-Track project UUID | Inventory ownership |
| `workload_id` | `cluster/namespace/kind/name` | Deployment identity |
| `service_id` | Registry key | Ownership and criticality join |
| `finding_id` | Source-stable id plus vulnerability id | Deduplication |
| `vuln_ids` | CVE plus aliases | KEV matching resolves through aliases |

Canonicalization is mandatory at the adapter. A purl with a trailing slash or a different case in the namespace is a different string and will fail to join, producing a silent false negative.

---

## 3. Base envelope

Every record, regardless of source:

```json
{
  "schema_version": "1.0",
  "record_id": "uuid",
  "record_type": "reachability|verification|finding|workload_observation|registry_entry",
  "source": {
    "layer": 1,
    "tool": "syft",
    "tool_version": "string",
    "connector_version": "string"
  },
  "observed_at": "RFC3339, when the source observed it",
  "ingested_at": "RFC3339, when the adapter received it",
  "ttl_seconds": 21600,
  "confidence": 0.0,
  "subject": {
    "component_purl": "pkg:maven/...",
    "image_digest": "sha256:...",
    "project_id": "uuid",
    "workload_id": "cluster/ns/Deployment/name",
    "service_id": "payments-api"
  }
}
```

`observed_at` and `ingested_at` are separate on purpose. The gap between them is how you detect a stalled feed. A single timestamp hides it.

`confidence` is 0 to 1 and means strength of evidence, not probability of correctness. It is assigned by rubric, not by feel.

---

## 4. Record types

### 4.1 Reachability finding, from Layer 1

```json
{
  "record_type": "reachability",
  "subject": { "component_purl": "pkg:maven/...", "image_digest": "sha256:..." },
  "vuln_ids": ["CVE-2021-44228", "GHSA-jfh8-c2jp-5v3q"],
  "reachability": {
    "level": "taint_path|call_path|class_loaded|class_present|structural_only|not_reachable|unknown",
    "method": "string, how it was determined",
    "entry_point": "string or null",
    "evidence_ref": "uri to the analysis artifact"
  },
  "confidence": 0.9
}
```

The `level` enum maps directly to factor `D` in [../docs/07-risk-model.md](../docs/07-risk-model.md). It is deliberately not boolean. Collapsing these levels to a yes or no loses the distinction Grgic et al. (2026) draws between structural exposure and genuine reachability.

`class_loaded` is only legitimate with runtime evidence behind it. Static analysis cannot produce it.

### 4.2 Verification result, from Layer 1

```json
{
  "record_type": "verification",
  "subject": { "image_digest": "sha256:..." },
  "verification": {
    "signature_present": true,
    "signature_verified": true,
    "provenance_attested": true,
    "provenance_verified": true,
    "expected_identity_matched": true,
    "trust_root": "string",
    "sbom_signature_verified": true,
    "outcome": "pass|fail|inconclusive",
    "failure_reason": "string or null"
  },
  "assurance_score": 100,
  "provenance_deficit": 0,
  "confidence": 1.0
}
```

`provenance_deficit = 100 - assurance_score` and feeds factor `P`. Every term in the risk model increases risk, so provenance enters as a deficit.

`outcome: inconclusive` is a first-class value, not a failure and not a pass. A verifier that cannot reach a trust root has not verified anything, and treating that as a pass is how unsigned artifacts get scored as trusted.

### 4.3 Finding, from Layer 2

```json
{
  "record_type": "finding",
  "subject": { "component_purl": "pkg:maven/...", "project_id": "uuid" },
  "vuln_ids": ["CVE-...", "GHSA-..."],
  "severity": { "cvss_version": "3.1", "base_score": 9.8, "vector": "string" },
  "epss": { "score": 0.94, "percentile": 0.99, "as_of": "date" },
  "kev": {
    "listed": true,
    "catalogs": ["cisa", "enisa"],
    "date_added": "date",
    "matched_via": "alias"
  },
  "analysis": {
    "state": "NOT_AFFECTED|FALSE_POSITIVE|IN_TRIAGE|EXPLOITABLE|RESOLVED",
    "justification": "string",
    "evidence_ref": "uri or null",
    "decided_by": "string",
    "decided_at": "RFC3339",
    "suppressed_by_policy": "rule-id or null"
  },
  "fixed_version": "string or null",
  "confidence": 1.0
}
```

Three fields carry more weight than they look.

`epss` may be entirely absent, because EPSS is assigned only to published CVEs. The consumer treats absence as unknown. A schema that defaults it to 0 silently deprioritizes every GHSA-only finding.

`kev.matched_via` records whether matching was direct or through alias resolution, which matters when explaining why a GHSA record triggered a KEV override.

`analysis.suppressed_by_policy` distinguishes a human verdict from an automatic vulnerability policy suppression. Those are very different assertions and conflating them is how auto-suppression hides risk.

### 4.4 Workload observation, from Layer 3

```json
{
  "record_type": "workload_observation",
  "subject": { "workload_id": "cluster/ns/Deployment/name", "service_id": "payments-api" },
  "containers": [
    {
      "name": "app",
      "requested_image": "registry/payments-api:v1.4.2",
      "running_digest": "sha256:...",
      "role": "main|init|sidecar"
    }
  ],
  "exposure": {
    "level": "public_unauth|public_auth|internal_cross_ns|cluster_internal|none|unknown",
    "evidence": ["Ingress/payments", "Service/LoadBalancer"],
    "determined_by": "string"
  },
  "runtime": {
    "last_activity_at": "RFC3339",
    "loaded_modules_observed": ["string"],
    "agent_present": true
  },
  "ownership": {
    "label_owner": "payments-platform",
    "registry_owner": "payments-platform",
    "disagreement": false
  },
  "criticality": {
    "label_tier": "tier-1",
    "registry_tier": "tier-1",
    "authority": "cmdb",
    "disagreement": false
  },
  "coverage": {
    "exposure_collector_healthy": true,
    "runtime_agent_present": true,
    "gaps": []
  },
  "ttl_seconds": 21600,
  "confidence": 0.85
}
```

`running_digest` comes from `status.containerStatuses[].imageID`, not from the requested image. The requested image is an intention. This is the fact.

`containers[]` includes init and sidecar roles because a vulnerable sidecar belongs to the platform team and must be routed differently.

`disagreement` fields exist because a team editing its own criticality label to lower its priority is a real behaviour, mostly innocent, and worth recording either way.

`coverage` is what stops a missing collector from being read as a safe workload.

### 4.5 Decision, from Layer 4

```json
{
  "record_type": "decision",
  "finding_id": "string",
  "subject": { "component_purl": "...", "image_digest": "...", "workload_id": "...", "service_id": "..." },
  "engine_version": "1.0.0",
  "score": 57.65,
  "band": { "low": 42.65, "high": 57.65 },
  "confidence": 0.62,
  "priority": "high",
  "overrides_applied": [],
  "factors": [
    { "name": "C", "value": 53, "source": "dtrack", "evidence_ts": "...", "confidence": 1.0, "unknown": false },
    { "name": "E", "value": 2,  "source": "epss",   "evidence_ts": "...", "confidence": 1.0, "unknown": false },
    { "name": "A", "value": 100,"source": "k8s",    "evidence_ts": "...", "confidence": 0.9, "unknown": false },
    { "name": "D", "value": 60, "source": "default","evidence_ts": null,  "confidence": 0.0, "unknown": true },
    { "name": "B", "value": 90, "source": "cmdb",   "evidence_ts": "...", "confidence": 1.0, "unknown": false },
    { "name": "P", "value": 0,  "source": "cosign", "evidence_ts": "...", "confidence": 1.0, "unknown": false }
  ],
  "join_rule_used": "digest_exact",
  "decided_at": "RFC3339"
}
```

The `factors` array is the reason this layer exists. When someone asks why this is high, the answer is six rows with sources and timestamps, including the honest admission that `D` was a default. A score that cannot explain itself gets overridden by whoever argues loudest.

`band` is not optional. This example is case C from [../docs/07-risk-model.md](../docs/07-risk-model.md) with unknown reachability, and the band crosses the medium/high boundary. Emitting only `57.65` would be false precision.

`join_rule_used` is what makes a misrouted ticket debuggable.

---

## 5. Freshness

| Evidence | TTL | On expiry |
|---|---|---|
| Runtime activity | 24 h | `unknown`, confidence penalty |
| Workload and exposure | 6 h | `unknown` |
| Ownership and criticality | 30 d | stale, usable with penalty |
| Reachability | Until component version changes | re-run required |
| SBOM, verification | Immutable for that digest | never expires |
| Vulnerability intel | Mirror age monitored | estate-wide confidence degradation |

Immutable evidence bound to a digest does not go stale. Observations do. A single retention policy across both is how a correlation engine ends up confidently scoring against last month's cluster.

---

## 6. Validation rules a consumer must enforce

| Rule | On violation |
|---|---|
| `schema_version` recognized | Reject, alert |
| At least one join key present | Reject, alert |
| `running_digest` well formed | Reject |
| No implicit numeric defaults | Reject |
| `confidence` in [0,1] | Reject |
| `observed_at` not in the future | Quarantine, investigate clock skew |
| `class_loaded` requires runtime evidence | Downgrade to `class_present`, log |
| `outcome: pass` requires `expected_identity_matched: true` | Downgrade to inconclusive |

That last rule is worth stating separately. A signature that verifies against the wrong identity is not a pass. It proves someone signed it, not that your pipeline did.

---

## 7. Versioning

Additive changes bump the minor version and consumers may ignore unknown fields. Removing a field, changing an enum's meaning, or changing a unit bumps the major version and consumers must reject unknown majors rather than guess.

The `D` level enum in particular must never gain a level silently, because it maps to a numeric score and a new level with no mapping would be coerced to something arbitrary.
