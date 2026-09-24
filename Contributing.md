# Contributing

Contributions should be narrow, reviewable, and grounded in the documented security properties.

## Before opening a change

- Search the [issue tracker](https://github.com/rovingclimber/adcs-enrollment-broker/issues) for non-sensitive proposals and defects.
- Follow the private process in [Security](Security) for suspected vulnerabilities.
- Use synthetic `example.test` identities and documentation address ranges.
- Do not include private infrastructure, real identities, credentials, keys, certificate requests, authentication traces, or production evidence.
- Do not copy implementation code from protocol-reference projects. Support protocol behavior with normative specifications and compatible-client evidence.

## Change requirements

Explain the concrete problem, resulting behavior, and affected security boundary. Add focused tests for changed behavior, update canonical documentation, and keep package locks and provenance inputs consistent.

Changes must preserve:

- fail-closed configuration;
- server-authoritative identity;
- proof-of-possession checks;
- one-submit behavior;
- strict issued-certificate validation;
- explicit signer-provider selection.

CI must never deploy or contact a live CA, directory, signer, or client.

## Local validation

Run the locked restore, public contracts, and publication commands in [Quick start](Quick-Start). Use the canonical [build and test guide](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/development/build-and-test.md) for provider-specific and release checks.

Passing CI is necessary but does not authorize a merge, release, deployment, certificate operation, or disclosure. Public releases follow the repository [release checklist](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/RELEASE_CHECKLIST.md).

Contributors must have the right to submit their work. Accepted contributions are distributed under the repository's [Apache License 2.0](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/LICENSE).

Canonical detail:

- [Contribution guide](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/CONTRIBUTING.md)
- [Governance](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/GOVERNANCE.md)
- [Support policy](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SUPPORT.md)
