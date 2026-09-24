# Security

AD CS Enrollment Broker handles certificate-enrollment authority. Treat it as a security-sensitive component.

## Core properties

- Client input cannot select subject, SAN claims, template, or issuer.
- Kerberos identity comes from the authenticated connection, never a header.
- Renewal requires possession of a current broker-issued certificate and its durable asset binding.
- Bootstrap approval binds one validated CSR and SPKI pair to one immutable asset.
- Malformed or oversized input fails before state, signer, directory, or CA work.
- CA submission is claimed durably before transport; ambiguous outcomes require reconciliation.
- Certificate release requires exact key, identity, usage, chain, and revocation validation.
- Signer provider selection is explicit; missing or conflicting settings fail before readiness.
- Public health traffic cannot invoke the private key.

The supported profile is deliberately constrained. Unsupported algorithms, extensions, actions, templates, providers, and state versions fail closed.

## Threats and controls

| Threat | Main controls | Residual production duty |
| --- | --- | --- |
| Client chooses privileged claims | Server-side identity mapping, allowlisted facts, exact template | Govern directory and facts administrators |
| Malformed SOAP or ASN.1 exhausts service | Raw byte, time, XML, token, and DER bounds | Rate-limit and monitor private ingress |
| Stolen pairing code authorizes bootstrap | Code only locates a CSR/SPKI-bound transaction; Kerberos approval authorizes | Govern technician groups and admitted peers |
| Duplicate or ambiguous issuance | Durable signer replay store and pre-transport journal | Reconcile CA state; back up coherent state |
| Broker compromise uses signing key | Separate authenticated signer and strict intent policy | Hardware-backed custody and independent signer administration |
| CA returns a wrong certificate | Exact key, claims, usage, chain, and revocation validation | Maintain trust and revocation availability |
| Configuration typo weakens policy | Unknown and overlapping keys fail before listener or key access | Review external overlays and ownership |
| Supply-chain substitution | Locked packages, pinned CI, SBOM, scans, provenance | Govern release signing and transparency |

## Lab-PoC boundary

The public tree is a lab proof of concept, not a production-readiness claim. The software PKCS#11 path is appropriate for development and lab validation. Production requires independently governed hardware or equivalent key custody, hardened host and network boundaries, a real secret provider, monitored backups and disaster recovery, capacity testing, organization-approved certificate policy, release signing, and external security assessment.

The published PoC also retains documented host/file trust and bounded serial-signer availability limits. Continuous fuzzing, coverage publication, and security data-flow analysis remain roadmap work. Review the exact accepted limitations in the canonical [`SECURITY.md`](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SECURITY.md).

## Report a vulnerability

Use GitHub's private vulnerability reporting: open **Security → Advisories → Report a vulnerability** in the [public repository](https://github.com/rovingclimber/adcs-enrollment-broker/security/advisories/new). Do not open a public issue for a suspected vulnerability.

Do not submit private keys, credentials, authentication tokens, production certificate requests, directory exports, or unrelated personal data. Test only systems and data you own or are explicitly authorized to assess.

Canonical detail:

- [Security policy](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SECURITY.md)
- [Trust model](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/security/trust-model.md)
- [Threat model](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/security/threat-model.md)
- [Release governance](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/security/release-governance.md)
