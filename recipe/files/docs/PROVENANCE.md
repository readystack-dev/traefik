# Provenance — Traefik (`v3.8.0-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/traefik/traefik
- Revision built: `v3.8.0` (commit `644b1f19cf031ec079cca10fad0c86e5ab7181b7`)
- Source tree: `d6b4d17cdaa0b58c0bae0dc46a4df80257ccfc1e29a0b633783a22e154c58cfa` over 2431 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796332973` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/traefik:v3.8.0-CE-ubuntu24.04-r2` — index digest `sha256:10df59a0a1a0adbbc6536e7a40284b1f6644fb2c4565bae1f6acf425a55e454d` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:455adeef960742dec08a35f945ab08f51da56c7a74013e84b197d8bfa661a947` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/traefik:v3.8.0-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 44 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, dependency versions readystack sets 13, pins in the kit's dockerfiles 15, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/traefik/trail/v3.8.0-CE-ubuntu24.04-r2.

