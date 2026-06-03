# Operational Evidence Second Run

Public-safe source contracts and checker inputs for FEAT-163, the second production-like
operational evidence run that proposes `RDY-DIM-007 8 -> 10`.

This repository is intentionally narrow. It publishes schemas, sanitized fixtures, result codes,
public checker inputs, package manifests, hash references, and reviewer-readable summaries for the
second-run operational package. It does not publish restricted operational evidence payloads.

## Repository Role

- Feature: `FEAT-163`
- Parent readiness blocker: `RDY-BLOCK-INTERNAL_AUDIT_95_DIM007-001`
- Target dimension: `RDY-DIM-007`
- Score movement: proposal-only `8 -> 10`
- Default branch: `main`

FEAT-154 remains the accepted first production-like run baseline. FEAT-163 must prove a distinct
second run with a new run id, run window, profile, evidence refs, and gate results. Reusing the
FEAT-154 package as the second run is a blocking validation failure.

## Layout

```text
schemas/
  second-production-like-run-source.schema.json
  second-production-like-run-package-manifest.schema.json
examples/
  release-baseline/
    second-production-like-run-source.json
  negative/
    second-production-like-run-negative-fixtures.json
  result-codes.json
packages/
  second-production-like-run/<run-id>/
    second-production-like-run-package.json
    second-production-like-run-manifest.json
```

Generated packages are expected under `packages/second-production-like-run/<run-id>/` after the
promoter/checker is implemented. Until then, the `examples/` tree is the public validation seed.

## Public Boundary

Allowed public material:

- Stable ids, branch names, commit hashes, manifest hashes, artifact hashes, and generated-at times.
- Sanitized source fixtures and expected result codes.
- Public-safe summaries, package manifests, no-payload restricted evidence refs, and non-claim
  wording.
- Negative fixtures that use redacted placeholders rather than real restricted material.

Restricted material that must not be committed here:

- Secrets, credentials, tokens, private keys, or signing material.
- Raw operational logs, telemetry payloads, private URLs, provider/account ids, or infrastructure
  inventory details.
- Support case details, operator contacts, incident notes, vulnerability details, exploit material,
  custody payloads, voter data, or reviewer-only evidence payloads.

When restricted evidence is needed, public artifacts may reference only an opaque restricted
evidence id, expected hash, visibility marker, and no-payload note. The restricted payload itself
must remain in the approved private reviewer location.

## Validation Contract

The checker must fail closed when:

- The second-run source reuses FEAT-154 as the run itself instead of a baseline reference.
- Required upstream refs are stale or missing.
- Monitoring, backup/restore, support handoff, security/support freshness, incident-response,
  postmortem, or no-secret gates are missing or blocked.
- Public outputs contain restricted operational material.
- The package claims direct readiness-register mutation or proposes any score movement other than
  proposal-only `RDY-DIM-007 8 -> 10`.

## Non-Claims

This repository does not certify production operations, customer managed-service readiness, public
authority approval, or final readiness-register mutation. It only provides public-safe inputs and
outputs for deterministic validation of the FEAT-163 evidence package.
