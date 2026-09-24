# Deployment

Keep every listener private. Separate the signer process, operating-system identity, authenticated socket, replay store, and key provider from the network-facing broker.

```mermaid
flowchart TB
  W[Windows clients] -->|private HTTPS: XCEP and WSTEP| L[Broker listeners]
  T[Technician clients] -->|private HTTPS and Kerberos| L
  L --> B[Broker policy process]
  B -->|LDAPS and Kerberos| D[Directory]
  B -->|read-only| F[(Facts overlay)]
  B -->|authenticated Unix socket| S[Isolated signer]
  S --> H[(Hardware HSM or lab software PKCS#11)]
  B -->|restricted HTTPS| C[AD CS enrollment service]
  B --> Q[(Durable state generation)]
  M[Private monitoring] --> B
```

## Configuration boundary

The committed settings contain no enrollment authority. Operators must explicitly supply:

| Area | Required decisions |
| --- | --- |
| Listener | Exact authority, transport, admitted peers, TLS identity, request bounds |
| Kerberos | Realm, service principal, credentials, channel binding, directory policy |
| Directory | TLS endpoint, base DN, exact machine and technician groups, timeouts |
| Facts | Owner-only facts, immutable assets, revision policy, audit and recovery paths |
| CA | HTTPS endpoint, pinned trust and revocation, exact template, response bounds |
| Signer | Explicit provider, generation pin, socket identity, replay store |
| State | Separate owner-only journal, bootstrap, quota, binding, and recovery stores |

Use [`.env.example`](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/.env.example) as a key catalogue and keep the real `.env` untracked. Placeholder and example values are deliberately non-runnable. Unknown, incomplete, duplicate, or overlapping security-sensitive settings stop startup.

Private keys, keytabs, signer authentication tokens, and PINs must be regular non-link files owned by the consuming process at exact mode `0600`, mounted read-only from a secret provider. Environment variables should contain only their in-container paths.

## Generation-based rollout

```mermaid
sequenceDiagram
  participant O as Operator
  participant N as New generation
  participant D as Dependencies
  participant A as Active generation
  participant P as Previous generation
  O->>N: Stage exact protected-CI artifact and overlay
  N->>N: Verify provenance, ownership, configuration
  N->>D: Run private readiness checks
  D-->>N: Ready
  O->>A: Atomically switch listeners to new generation
  A-->>O: Native smoke and health evidence
  alt acceptance fails
    O->>A: Stop failed generation
    O->>P: Reactivate preserved compatible generation
  else acceptance passes
    O->>P: Retain stopped for rollback window
  end
```

Rollback changes the application and its compatible state as one controlled action. Preserve the previous image, configuration, signer generation, replay data, and journals until the rollback window closes. Every schema change needs an explicit forward and reverse compatibility decision.

The included Compose file demonstrates generic wiring. It does not define production orchestration, firewall policy, backup, or secret management.

Canonical detail:

- [Deployment topology and rollback](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/deployment/topology.md)
- [Configuration reference](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/reference/configuration.md)
- [Build and protected artifacts](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/development/build-and-test.md)
