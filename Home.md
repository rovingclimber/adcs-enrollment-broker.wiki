# AD CS Enrollment Broker

AD CS Enrollment Broker is a policy and registration-authority layer between native Windows certificate-enrollment clients and Microsoft Active Directory Certificate Services (AD CS). It implements the supported portions of MS-XCEP and MS-WSTEP while keeping certificate identity under server-side policy.

```mermaid
flowchart LR
    W[Windows client] -->|MS-XCEP / MS-WSTEP| B[AD CS Enrollment Broker]
    T[Technician] -->|Kerberos approval| B
    D[Directory and facts authority] -->|identity and policy facts| B
    B -->|restricted enrollment| C[Microsoft AD CS]
    B -->|approved signing intent| S[Isolated signer]
    C -->|issued certificate| B
    B -->|validated certificate| W
```

The client generates and retains its private key. The broker authenticates the requester, resolves authoritative identity and facts, replaces client-supplied certificate claims with approved values, and validates the CA result before returning it.

## Supported enrollment paths

| Path | Authentication and authority |
| --- | --- |
| Domain enrollment | The Windows computer authenticates with Kerberos; the broker resolves current directory identity and facts. |
| Guarded bootstrap | An admitted workgroup client submits a bounded CSR; an authenticated technician binds the transaction to an immutable asset. |
| Renewal | The client proves possession of an existing broker-issued certificate; the broker verifies its durable asset binding and re-evaluates current facts. |

Every path validates proof of possession. None allows the client to choose its subject, SAN claims, template, or CA.

## Read this Wiki

- [Quick start](Quick-Start) proves that the public snapshot builds and its fail-closed contracts pass.
- [Architecture](Architecture) explains components, trust boundaries, and durable state.
- [Enrollment flows](Enrollment-Flows) traces domain enrollment, guarded bootstrap, renewal, signing, and certificate lifecycle.
- [Deployment](Deployment) covers private topology, configuration, signer separation, and rollback.
- [Operations](Operations) covers routine checks, change order, and incident priorities.
- [Security](Security) summarizes the security model, threat boundary, and lab-PoC limitations.
- [Troubleshooting](Troubleshooting) maps common symptoms to safe checks.
- [Contributing](Contributing) describes the expected change and disclosure process.

## Status and scope

The public tree is a **lab proof of concept**. It includes product source, synthetic tests, and publication-safe documentation. It does not include deployment records, private topology, operational evidence, credentials, certificate identifiers, or private Git history. Software PKCS#11 is suitable for development and lab testing; production requires independently governed key custody and the other controls described in [Security](Security).

The default configuration is deliberately non-operational: it exposes a loopback development listener and keeps enrollment disabled. Enabling enrollment requires a reviewed deployment overlay, authenticated private listeners, directory and CA integration, signer isolation, durable state, trust and revocation inputs, and native Windows interoperability testing.

> **Canonical documentation:** The reviewed Markdown under [`docs/`](https://github.com/rovingclimber/adcs-enrollment-broker/tree/main/docs), plus the repository policies and configuration examples, is the source of truth. This Wiki is a navigable introduction. When the two differ, follow the repository.

## Project links

- [Documentation site](https://rovingclimber.github.io/adcs-enrollment-broker/)
- [Source repository](https://github.com/rovingclimber/adcs-enrollment-broker)
- [Canonical documentation](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/index.md)
- [Security policy](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SECURITY.md)
- [Support policy](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SUPPORT.md)
- [Apache License 2.0](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/LICENSE)
