# Provenance — Traefik (`v3.8.0-CE-ubuntu24.04-r5`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/traefik/traefik
- Revision built: `v3.8.0` (commit `644b1f19cf031ec079cca10fad0c86e5ab7181b7`)
- Source tree: `d6b4d17cdaa0b58c0bae0dc46a4df80257ccfc1e29a0b633783a22e154c58cfa` over 2431 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1798104185` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/traefik:v3.8.0-CE-ubuntu24.04-r5` — index digest `sha256:4af3ff1faf13baa6070bf44cc3d78d1742c2d56c01e00e6a57dbee79c43b8d1d` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:4d2b30743272d53a66326758843eda48a989f97a7a91ff9354ed0384a316f983` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/traefik:v3.8.0-CE-ubuntu24.04-r5`

## Pinned inputs, and why

- 44 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, dependency versions readystack sets 13, pins in the kit's dockerfiles 15, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.trail.json`, published beside this archive and signed with the release key (`ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.trail.json.sigstore`), and readable at https://readystack.dev/products/traefik/trail/v3.8.0-CE-ubuntu24.04-r5.

