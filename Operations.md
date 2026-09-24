# Operations

## Routine checks

- Monitor public liveness separately from private dependency readiness.
- Alert on signer rejection, replay conflict, journal reconciliation, quota pressure, facts revision failure, and certificate validation failure.
- Verify directory, CA, DNS, time, chain, and revocation freshness.
- Reconcile every ambiguous CA submission before allowing another attempt.
- Test restoration of the complete durable-state and signer generation.

Public health must be constant or cached. It must never exercise the signing key or turn ordinary traffic into a directory or CA probe. Detailed readiness belongs on a private operator plane.

## Planned change order

1. Export and verify the exact protected-CI artifact and provenance.
2. Stage a new immutable application generation.
3. Materialize secrets and configuration with correct ownership.
4. Validate configuration and private readiness before listener cutover.
5. Run synthetic and then native protocol smoke tests.
6. Retain the previous stopped generation and its evidence for rollback.

## Facts updates

```mermaid
sequenceDiagram
  participant O as Authorized operator
  participant W as Local workbench
  participant P as Reviewed publisher
  participant F as Active facts store
  participant A as Audit and recovery store
  O->>W: Edit allowlisted mutable facts
  W-->>O: Draft preview and content digest
  O->>P: Submit reviewed draft and expected revision
  P->>P: Authenticate actor; verify digest and revision
  P->>A: Write recovery copy and chained audit entry
  P->>F: Atomic publish
```

The workbench creates drafts but cannot publish. The publisher protects immutable asset identity, accepts only allowlisted fields, applies optimistic revision checks, and records a hash-linked audit entry. Facts affect the next enrollment or renewal; they do not rewrite an existing certificate.

## Incident priorities

Stop affected enrollment listeners when identity facts, signer policy, CA trust, journal integrity, or durable bindings cannot be established. Preserve state and sanitized metadata for reconciliation. Do not relax certificate validation, delete consumed markers, or replay a request to make the service appear healthy.

Logs and support bundles must exclude raw SOAP, CSRs, private keys, PINs, keytabs, authentication tokens, and private topology. Use correlation identifiers, hashes, and sanitized state names.

Canonical detail:

- [Operations guide](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/operations.md)
- [Facts update flow](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/facts-flow.md)
- [Certificate lifecycle](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/protocols/certificate-lifecycle.md)
