# Enrollment flows

The broker supports three enrollment paths. Each is a fresh policy decision and each fails closed when identity, proof, facts, state, signer policy, CA trust, or certificate validation cannot be established.

## Domain enrollment

```mermaid
sequenceDiagram
  participant W as Windows client
  participant B as Broker
  participant D as Directory and facts
  participant S as Isolated signer
  participant C as AD CS
  W->>B: Kerberos-authenticated GetPolicies
  B->>D: Resolve machine and current facts
  B-->>W: Filtered XCEP policy
  W->>B: WSTEP Issue with CMC and PKCS#10 proof
  B->>B: Bound parsing and proof validation
  B->>D: Fresh identity and facts lookup
  B->>S: Canonical approved signing intent
  S-->>B: Bound CMC signature
  B->>B: Claim submission journal
  B->>C: Restricted template enrollment
  C-->>B: Issued response
  B->>B: Validate key, identity, usage, chain, revocation
  B-->>W: Validated WSTEP response
```

## Guarded bootstrap

```mermaid
sequenceDiagram
  participant W as Workgroup client
  participant B as Broker
  participant T as Technician
  participant A as Asset catalogue
  W->>B: Bounded anonymous Issue from admitted peer
  B->>B: Validate CSR, reserve quota, bind CSR and SPKI
  B-->>W: Pending transaction and short pairing code
  T->>B: Kerberos approval for transaction and asset
  B->>A: Validate immutable asset
  A-->>B: Authoritative identity and facts
  W->>B: QueryTokenStatus for exact transaction
  B->>B: Recheck binding, approval, expiry, one-submit state
  B-->>W: Validated certificate or terminal failure
```

The pairing code only locates a transaction. It grants no authority and is never derived from the private key. Approval requires authenticated technician policy and an existing immutable asset. The final certificate remains bound to the original CSR and public key.

## Renewal

```mermaid
sequenceDiagram
  participant W as Enrolled client
  participant B as Broker
  participant D as Directory and facts
  participant C as AD CS
  W->>B: mTLS XCEP and WSTEP renewal
  B->>B: Validate certificate and durable binding
  B->>D: Re-read authoritative identity and facts
  D-->>B: Current approved values
  B->>C: Journaled restricted renewal
  C-->>B: Replacement certificate
  B->>B: Validate exact key and certificate policy
  B-->>W: Replacement certificate
```

Windows selects a suitable certificate according to native policy and certificate properties. Operators should retire superseded certificates when multiple simultaneously suitable certificates would make selection ambiguous.

## Signer and replay

```mermaid
sequenceDiagram
  participant B as Broker
  participant S as Signer
  participant R as Replay store
  participant K as PKCS#11 key
  B->>S: Authenticated PKS2 signing intent
  S->>S: Validate schema, generation, profile, correlation, digest
  S->>R: Atomically claim correlation and request digest
  alt first valid request
    R-->>S: Claimed
    S->>K: Sign approved digest
    K-->>S: Signature
    S-->>B: Bound signature response
  else replay or policy mismatch
    R-->>S: Existing or conflict
    S-->>B: Fail closed without key use
  end
```

## Certificate lifecycle

```mermaid
stateDiagram-v2
  [*] --> Candidate: CSR and authenticated identity
  Candidate --> Approved: Current facts and policy pass
  Approved --> Submitted: Signer accepts and journal claims
  Submitted --> Issued: CA returns certificate
  Submitted --> Reconcile: Outcome is ambiguous
  Reconcile --> Issued: Existing request is matched
  Issued --> Bound: Key, identity, usage, chain and revocation pass
  Bound --> RenewalDue: Native policy threshold reached
  RenewalDue --> Approved: mTLS proves certificate and binding
  Bound --> Revoked: Administrative or security event
  Bound --> Expired: No valid renewal
```

Canonical detail:

- [Enrollment flows](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/enrollment-flows.md)
- [Signer and replay](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/signer-flow.md)
- [Facts updates](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/facts-flow.md)
- [Certificate lifecycle](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/certificate-lifecycle.md)
