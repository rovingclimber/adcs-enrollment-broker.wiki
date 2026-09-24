# Troubleshooting

These checks preserve the broker's fail-closed boundary. If a dependency or security decision is uncertain, stop the affected listener and investigate rather than weakening validation.

| Symptom | Safe checks | Never use as a fix |
| --- | --- | --- |
| Policy discovery fails | Confirm listener authority, Kerberos service principal, clock, DNS, and directory policy | Enable anonymous domain enrollment |
| Bootstrap remains pending | Check transaction expiry, admitted peer, immutable asset, and authenticated approval audit | Treat the six-digit code as authority |
| Signer is not ready | Check explicit provider, generation, socket/token ownership, PKCS#11 token, and replay-store version | Fall back silently to a PEM key |
| Request outcome is unknown | Inspect sanitized journal state and reconcile the correlation with the CA | Resubmit blindly or delete the marker |
| Issued certificate is rejected | Compare key, subject, SAN, EKU, usage, chain, and revocation with approved values | Disable certificate or revocation checks |
| Renewal selects the wrong certificate | Review native policy and remove superseded suitable certificates | Assume Windows pins one certificate |
| Facts publish conflicts | Compare expected/current revisions and audit hashes; create a new reviewed draft | Edit the active store by hand |
| New generation fails acceptance | Stop it and reactivate the preserved compatible generation | Destroy previous state during cutover |

## Evidence to collect

Use the smallest sanitized evidence set that establishes the failing boundary:

- application version and source commit;
- synthetic reproduction steps;
- correlation identifiers and timestamps;
- relevant configuration **names with values removed**;
- sanitized state version and outcome;
- expected behavior and actual behavior.

Keep raw SOAP, CSRs, private keys, PINs, keytabs, authentication tokens, private identities, and topology out of logs, support bundles, issues, and discussions.

Use the [issue tracker](https://github.com/rovingclimber/adcs-enrollment-broker/issues) for non-sensitive reproducible defects. Follow [Security](Security) for suspected vulnerabilities.

Canonical detail:

- [Troubleshooting guide](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/troubleshooting.md)
- [Support policy](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/SUPPORT.md)
