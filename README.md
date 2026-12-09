[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Frabbitmq-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/rabbitmq) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/rabbitmq)](https://hub.docker.com/r/readystack/rabbitmq)

# RabbitMQ: ReadyStack build kit

The offline build kit for the Docker image `readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [4.4.1-CE-ubuntu24.04-r5](https://github.com/readystack-dev/rabbitmq/releases/tag/4.4.1-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/rabbitmq/tags), manifest digest `sha256:e31ed25b35e8d165d87a3adcf991de2fdf7e77ae25b60a102fde926b10440e54`
- Product page: https://readystack.dev/products/rabbitmq
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=rabbitmq

## The image

Single container running a single-node RabbitMQ broker: the rabbitmq-server launcher script (PID 1) starts one self-contained Erlang/OTP VM (the BEAM VM). RabbitMQ IS its own datastore: an embedded metadata store (Khepri; the `khepri_db` feature flag is enabled) plus the message/queue store, all on the local filesystem under /var/lib/rabbitmq. NO relational/SQL database, NO external store, NO sidecar. The rabbitmq_management (UI + REST API) and rabbitmq_prometheus (metrics) plugins are enabled at build time. The image IS the complete running instance.

## Who uses RabbitMQ and why

Developers and operations teams who connect applications, microservices and IoT devices through messaging.

RabbitMQ is an open-source messaging and streaming broker. It supports several open protocols, including AMQP, MQTT and STOMP, and offers replicated queues and streams for data safety.

A typical use: A web shop must not lose orders when its invoicing service is slow or down. The shop publishes each order to a RabbitMQ queue, the invoicing service works through the queue at its own pace, and a replicated queue keeps the orders safe if a broker node fails.

From the upstream project's own description: https://github.com/rabbitmq/rabbitmq-server, https://www.rabbitmq.com/.

RabbitMQ is distributed under its upstream licence (MPL-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [4.4.1-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/rabbitmq/releases/tag/4.4.1-CE-ubuntu24.04-r5): `ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r5.tar.gz` (743.3 MB), SHA-256 `c76a161fc57502189f1fa5717b8261325480e1e544c2be2ec5d2cfa876298c30`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r5.tar.gz
cd 4.4.1-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/rabbitmq/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
