# Architecture

The broker is a narrow registration-authority boundary. It accepts only the supported Microsoft enrollment profiles, derives certificate identity from authenticated context and authoritative facts, and submits a restricted request to AD CS.

## System context

```mermaid
flowchart LR
  WC[Windows client] -->|private HTTPS\nMS-XCEP / MS-WSTEP| BP[Broker policy process]
  TC[Technician client] -->|Kerberos approval| BP
  BP -->|LDAPS / Kerberos| DI[Directory]
  BP -->|read-only| FA[(Facts and asset catalogue)]
  BP -->|authenticated local intent| SI[Isolated signer]
  SI --> KS[(PKCS#11 key store)]
  BP -->|journaled restricted request| CA[AD CS enrollment service]
  CA -->|issued result| BP
  BP -->|validated certificate| WC
```

The Windows client owns its private key and presents proof material. It cannot select privileged certificate claims. The broker owns the policy decision. The isolated signer independently restricts how its key may be used, but it does not establish directory truth.

## Broker components

```mermaid
flowchart TB
  I[Ingress bounds] --> A[Kerberos / mTLS authentication]
  A --> Z[Route authorization]
  Z --> F[Authoritative facts resolver]
  F --> P[Enrollment policy]
  P --> J[Submission journal]
  P -->|canonical signing intent| S[Signer policy and replay validator]
  J -->|single guarded submit| C[CA enrollment service]
  C --> V[Issued certificate validator]
  Q[(Bootstrap transactions and quota)] --> P
  B[(Certificate bindings)] --> P
  R[(Signer replay store)] --> S
```

Ingress bounds raw bytes, read time, XML structure, text, and decoded tokens before DOM, ASN.1, state, signer, or CA work. The issued-certificate validator checks the public key, subject, SAN set, EKU, key usage, chain, and revocation policy before release.

## Trust boundaries

| Boundary | Trust placed in it | Required constraint |
| --- | --- | --- |
| Client | Generates and retains the private key; presents native proof | Cannot select subject, SAN, template, or CA |
| Broker | Authenticates, resolves facts, decides policy, validates output | Dedicated identity, bounded listeners, owner-only state |
| Signer | Enforces intent schema, generation, digest, and replay policy | Separate process/UID and socket; production hardware or equivalent custody |
| Directory and facts | Supply current identity and policy facts | Authenticated transport, exact scopes and groups, audited updates |
| CA | Issues through a restricted template and service identity | Minimal enrollment authority, pinned trust, working revocation |

## Durable state is security state

Submission journals, bootstrap transactions, quotas, certificate bindings, facts audit chains, and replay stores must survive restart. Unknown versions and ambiguous outcomes fail closed. Back up and restore compatible state and application generations together; restoring only the image is insufficient.

The signer replay store prevents duplicate key use. The broker submission journal separately prevents a retry from becoming a second CA submission. An ambiguous CA result requires reconciliation, never a blind retry.

Canonical detail:

- [System context](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/architecture/system-context.md)
- [Components](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/architecture/components.md)
- [Trust boundaries and state](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/architecture/trust-boundaries.md)
