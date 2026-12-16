# Traefik v3.8.0 — ReadyStack release `v3.8.0-CE-ubuntu24.04-r4`

Generated 2026-12-16 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/traefik:v3.8.0-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:28e9260842fd4f0bd98ec143fdaca889ecf3642d6aa39d66544874a865f54f72` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:c1508ec4b2f723f29df1ccef3758278e5e4a1d960f1e207539e1ab00c0f03bc3` [`TARGET_DIGEST.txt`].
- **Upstream:** Traefik v3.8.0 built from source at `v3.8.0` of https://github.com/traefik/traefik — upstream notes: https://github.com/traefik/traefik/releases/tag/v3.8.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `traefik`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v3.8.0-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (v3.8.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.58.0`: not raised, upstream already pins `v0.59.0` (shipped: `v0.60.0`)
  - `golang.org/x/net` at least `v0.62.0`: not raised, upstream already pins `v0.63.0` (shipped: `v0.64.0`)
  - `golang.org/x/sys` at least `v0.49.0`: not raised, upstream already pins `v0.50.0` (shipped: `v0.50.0`)
  - `golang.org/x/text` at least `v0.43.0`: not raised, upstream already pins `v0.44.0` (shipped: `v0.44.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.85.0` (shipped: `v1.85.0`)
  - `github.com/andybalholm/brotli` at least `v1.2.7`: not raised, upstream already pins `v1.2.7` (shipped: `v1.2.7`)
  - `github.com/klauspost/compress` at least `v1.20.3`: not raised, upstream already pins `v1.20.4` (shipped: `v1.20.4`)
- Traefik v3.8.0 is unchanged from the release this supersedes (v3.8.0-CE-ubuntu24.04-r3); this release rebuilds it. Changes: golang.org/x/net moves from v0.63.0 to 0.64.0 (GO-2026-7051, GO-2026-7052). Settings and ports are those of v3.8.0-CE-ubuntu24.04-r3. The image keeps no data and uses no volumes: remove the old container and run this image with the same settings.

## Security status at release (measured 2026-12-16)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `traefik` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/traefik:v3.8.0-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:c1508ec4b2f723f29df1ccef3758278e5e4a1d960f1e207539e1ab00c0f03bc3`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 use cases passed (5 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): Security report: Lists the enforced golang.org/x/net floor as v0.62.0 instead of the v0.64.0 floor enforced by Dockerfile.vendor:71 and recorded in PINS.md:139. [`RSD-traefik-679e223a65`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): States golang.org/x/net was 'not raised' above upstream's v0.63.0 with an enforced floor of v0.62.0, contradicting '(shipped: v0.64.0)', RELEASE_NOTES.md:25, Dockerfile.vendor:71, and PINS.md:139. [`RSD-traefik-3a00e80653`]

## Defects fixed

- 8 problems found before release and fixed before it shipped (8 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/traefik:v3.8.0-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

