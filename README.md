# terraform-provider-vnprox

A Terraform provider for [vnprox](https://github.com/bgovanlu/vnprox), a visual networking add-on
for Proxmox VE. **Planning stage — no provider code exists here yet.** This repository is seeded
(T-3303) so the contract it will bind to, and the shape of the work, are on the record before the
implementation starts — not to claim a working provider exists.

## What this would bind to

vnprox publishes a stable automation contract for exactly this purpose:
[`docs/automation-contract.json`](https://github.com/bgovanlu/vnprox/blob/main/docs/automation-contract.json)
in the main repository — a versioned list of the routes an automation client needs (mint a token,
render current cluster intent as a spec, diff a tracked spec against live state into a draft
changeset, validate/apply/confirm, poll status). A release tag publishes a version-stamped copy of
this file (`packaging/publish-release.sh`) alongside a matching
[`docs/openapi.json`](https://github.com/bgovanlu/vnprox/blob/main/docs/openapi.json). Read
`docs/api.md`'s "Automation contract" section in the main repository for the full picture,
including how vnprox's change engine (stage → validate → diff → apply → confirm/rollback) maps
onto Terraform's plan/apply model.

## Why nothing is implemented yet

Building a real, correct Terraform provider — schema, CRUD mapped onto the change engine's
lifecycle, acceptance tests against a real or mocked vnprox daemon — is substantial work in its
own right, deserving its own dedicated effort rather than a rushed first pass bundled into
standing up vnprox's public infrastructure (T-3301/T-3302/T-3303). This repository exists now so
that work has a home and a documented starting contract; the provider itself is a separate,
future undertaking.

## License

Apache-2.0 (`LICENSE`), matching the main `vnprox` repository.
