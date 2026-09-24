# Quick start

This path proves that the public snapshot builds and that its fail-closed public contracts pass. It does **not** create a usable enrollment authority.

## Prerequisite

Install the .NET 10 SDK, then clone the repository and enter its root directory.

## Restore, test, and publish

```bash
dotnet restore PkiProxy.slnx --locked-mode \
  -p:NuGetAudit=true -p:NuGetAuditMode=all -p:TreatWarningsAsErrors=true

dotnet run --no-restore \
  --project tests/PkiProxy.PublicContractTests -c Release

dotnet publish src/PkiProxy.Api/PkiProxy.Api.csproj \
  -c Release --no-restore \
  /p:UseAppHost=false /p:PathMap="$(pwd)=/_/src"
```

The contract harness uses synthetic identities and checks representative bounded parsing, authoritative claim mapping, and explicit signer-provider selection. Package versions are locked.

## Build the documentation

With MkDocs Material 9.6.20 installed:

```bash
mkdocs build --strict -f mkdocs.yml
python3 tools/check-doc-links.py .
```

The generated `site/` directory is disposable. Reviewed Markdown, Mermaid diagrams, and `mkdocs.yml` remain canonical.

## Before enabling any listener

1. Read [Architecture](Architecture) and [Security](Security).
2. Design a private topology with a separated signer.
3. Review every required decision in the [configuration reference](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/reference/configuration.md).
4. Keep environment-specific values outside the source checkout and images.
5. Establish owner-only custody for secrets and durable stores.
6. Prove rollback before cutover.
7. Run native Windows interoperability and failure tests in an isolated estate.

Start from [`.env.example`](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/.env.example). Its `CHANGE_ME`, `example.test`, and TEST-NET values are intentionally rejected or non-operational until an operator supplies reviewed deployment values.

For exact commands and release artifact guidance, use the canonical [build and test guide](https://github.com/rovingclimber/adcs-enrollment-broker/blob/main/docs/development/build-and-test.md).
