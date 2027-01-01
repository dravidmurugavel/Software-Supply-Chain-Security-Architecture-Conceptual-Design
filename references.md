# References

Literature cited by the design, followed by the tool documentation checked while writing this repository.

---

## Literature

1. Bi, T., Xia, B., Xing, Z., Lu, Q., and Zhu, L. (2024). On the way to SBOMs: Investigating design issues and solutions in practice. *ACM Transactions on Software Engineering and Methodology*, 33(6), Article 149. https://doi.org/10.1145/3654442

   Grounds the Layer 1 requirement for automated SBOM generation and continuous updating across the lifecycle.

2. Márquez, A. G., Varela-Vaca, Á. J., Reina Quintero, A. M., and Gómez-López, M. T. (2027). VEXGen: Automating vulnerability exploitability eXchange generation for software projects. *Computers and Security*, 172, Article 105164. https://doi.org/10.1016/j.cose.2026.105164

   Grounds the treatment of reachability as an input to a machine readable affect verdict rather than a dashboard annotation.

3. O'Donoghue, E., Reinhold, A. M., and Izurieta, C. (2024). Assessing security risks of software supply chains using software bill of materials. In *Proceedings of the 2024 IEEE International Conference on Software Analysis, Evolution and Reengineering, Companion (SANER-C)*, pp. 134-140. IEEE. https://doi.org/10.1109/SANER-C62648.2024.00023

   Grounds the multi-factor approach: prioritization needs severity correlated with occurrence, not severity alone.

4. OWASP Foundation. (n.d.). *CycloneDX: Bill of materials standard*. https://cyclonedx.org/

   The SBOM and VEX interchange format across every layer boundary.

5. OWASP Foundation. (n.d.). *OWASP Dependency-Track*. https://owasp.org/www-project-dependency-track/

   The Layer 2 platform.

6. Grgic, L., Maksimovic, L., and Laskov, P. (2026). Propagation model for SSC attacks: Why SBOM (tools) don't tell the whole truth. In *Availability, Reliability and Security (ARES 2026) International Workshops*. Springer. https://doi.org/10.1007/978-3-032-35579-9_30

   The distinction between structural dependency exposure, class presence, code reachability and taint paths. The strongest single justification for Layer 4 and for the reachability rubric having more than two levels.

7. Yu, S., Song, W., Hu, X., and Yin, H. (2024). On the correctness of metadata-based SBOM generation: A differential analysis approach. In *2024 54th Annual IEEE/IFIP International Conference on Dependable Systems and Networks (DSN)*. IEEE. https://doi.org/10.1109/DSN58291.2024.00018

   Grounds the Layer 1 rule that lock files and installed artifacts outrank declared metadata, and the Layer 4 rule that SBOM quality is a confidence input.

8. Zhou, L., Dacier, M., and Konstantinou, C. (2026). A reality check on SBOM-based vulnerability management: An empirical study and a path forward. arXiv. https://doi.org/10.48550/arXiv.2511.20313

   Grounds the reachability requirement: vulnerable components that are not exploitable in the application generate false positives that contextual analysis must filter.

---

## Tool documentation checked for this repository

These confirm that the capabilities the design assumes exist in the pinned version. A conceptual architecture that assumes a nonexistent feature is not a conceptual architecture, it is a mistake.

| Source | What it confirms |
|---|---|
| https://dependencytrack.org/features/ | CEL expression policy engine, vulnerability policies, EPSS, CycloneDX SBOM/HBOM/VEX/VDR, REST API, CEL filtered webhook notifications, OIDC/AD/LDAP |
| https://dependencytrack.org/news/dependency-track-5-0/ | v5.0 general availability, CEL policy engine introduced |
| https://dependencytrack.org/news/dependency-track-5-1/ | KEV mirroring in 5.1.0. CISA and ENISA EU catalogs on by default, VulnCheck opt-in with a token. Matching on CVE ID resolved through aliases. Component-scoped VEX export |
| https://dependencytrack.org/download/ | v5.2 is the current line, with breaking changes and a v4 to v5 migration path |
| https://docs.dependencytrack.org/usage/community-usage-examples/ | EPSS is assigned only to published CVEs. Findings sourced from GitHub Advisories, OSV or Snyk carry no EPSS score |
| https://offensive360.com/discoveries/ghsa-58v4-33qg-wxj8-dependency-track-oidc-login/ | GHSA-58v4-33qg-wxj8. Affected 5.0.0 to 5.2.2 and everything before 4.14.8. Fixed in 5.2.3 and 4.14.8 |
| https://github.com/anchore/syft | Syft CycloneDX JSON and XML output |

Two of these shape the design rather than just confirming it.

**EPSS coverage is partial.** Only published CVEs get an EPSS score. A GHSA-only or OSV-only finding has no `E` value. The risk model treats that as uncertainty rather than zero, worked through in [docs/07](docs/07-risk-model.md).

**KEV matching resolves through aliases.** A CISA assertion against CVE-2021-44228 also flags the GHSA record for the same flaw. The KEV override can therefore fire on a finding that has no EPSS score, which is exactly where the override earns its place.

---

## Version pin rationale

Dependency-Track 5.0.0 through 5.2.2 accepted an OIDC access token that the identity provider had issued to a different application, and logged the caller in as that user with that user's teams and permissions. ID tokens were validated against the configured client id. Access tokens were not, so nothing checked which client the token belonged to. The fix in 5.2.3 and 4.14.8 requires a valid ID token issued to the configured client and makes `dt.oidc.client-id` mandatory when OIDC is enabled.

For an enterprise this is not a footnote. Dependency-Track holds the full component inventory of every project, the findings, the suppression history, and in this design the API surface that drives remediation. An authentication bypass into it hands over the map of everything you run and everything you have not fixed. The pin is load-bearing, and Layer 2 gets a tighter patch SLA than the applications it monitors.
