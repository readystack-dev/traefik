[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Ftraefik-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/traefik) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/traefik)](https://hub.docker.com/r/readystack/traefik)

# Traefik: ReadyStack build kit

The offline build kit for the Docker image `readystack/traefik:v3.8.0-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v3.8.0-CE-ubuntu24.04-r5](https://github.com/readystack-dev/traefik/releases/tag/v3.8.0-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/traefik:v3.8.0-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/traefik/tags), manifest digest `sha256:4af3ff1faf13baa6070bf44cc3d78d1742c2d56c01e00e6a57dbee79c43b8d1d`
- Product page: https://readystack.dev/products/traefik
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=traefik

## The image

Single container, single static binary, foreground process. No relational database, no user accounts. Only the FILE provider is enabled by default (--providers.file.filename=/etc/traefik/traefik-dynamic.yml, baked into the image's ENTRYPOINT; the shipped file is an empty configuration, {}); the docker, kubernetes and other providers are off until you add their flag as an extra command-line argument (see Docker provider in the handbooks). Mounting /var/run/docker.sock by itself changes nothing (tested).

## Who uses Traefik and why

Teams running services on container platforms such as Kubernetes who want routing that follows services as they change.

Traefik is an HTTP reverse proxy and load balancer that reads your infrastructure, such as Kubernetes, and configures its routes automatically and dynamically, including HTTPS certificates.

A typical use: A team deploys new microservices to Kubernetes every week. Each service declares its host name in its own configuration; Traefik notices it, starts routing traffic to it and obtains a certificate for it, with no edits to a central proxy configuration.

From the upstream project's own description: https://github.com/traefik/traefik.

Traefik is distributed under its upstream licence (MIT); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v3.8.0-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/traefik/releases/tag/v3.8.0-CE-ubuntu24.04-r5): `ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.tar.gz` (525.1 MB), SHA-256 `7ed047f7b0603d2c4afe58a0d09133b8cd82269d3194ce57b01270b4a3e0b5e9`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.tar.gz
cd v3.8.0-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-traefik-v3.8.0-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/traefik/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
