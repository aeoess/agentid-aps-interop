# agentid-aps-interop

Cross-implementation interop fixtures for **AgentID** (getagentid.dev) and **Agent Passport System** (aeoess).

## Purpose
Test vectors, signed fixtures, and crosswalk documentation proving that AgentID attestation envelopes and APS governance_attestation envelopes compose as independent signals on the same agent identity, verifiable offline against each issuer's JWKS.

## Layout
- `fixtures/agentid/` — AgentID-issued signed attestations
- `fixtures/aps/` — APS-issued signed governance_attestations
- `fixtures/composed/` — multi-attestation envelopes carrying both
- `crosswalk/` — field-name mapping between the two vocabularies
- `scripts/` — verification utilities (no SDK dependency)

## Verification
Both sides produce Ed25519-signed, JCS-canonicalized envelopes. Verification requires only the issuer JWKS; no SDK needed.

- AgentID JWKS: https://getagentid.dev/.well-known/jwks.json
- APS JWKS: https://gateway.aeoess.com/.well-known/jwks.json

## Contributing
@haroldmalikfrimpong-ops (AgentID) and @aeoess (APS) are co-maintainers. Fixtures ship as PRs; any third-party system implementing the composed envelope is welcome to contribute verification results.
