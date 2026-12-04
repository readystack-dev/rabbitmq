# RabbitMQ 4.4.1 — ReadyStack release `4.4.1-CE-ubuntu24.04-r4`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:3fc2e30864b261026f41d2e2d035ef61ad115a38ab99bd1a948bc7bbc41cd884` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:3947b034200ad4c31a876671d7e2c5d1cb3c3c86613edccebe493dc2219f88a1` [`TARGET_DIGEST.txt`].
- **Upstream:** RabbitMQ 4.4.1 built from source at `v4.4.1` of https://github.com/rabbitmq/rabbitmq-server — upstream notes: https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `rabbitmq`.
- **Build:** `source-rebuild-erlang`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `4.4.1-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (4.4.1); ReadyStack rebuild.
- RabbitMQ 4.4.1 is unchanged from the release this supersedes (4.4.1-CE-ubuntu24.04-r3); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of 4.4.1-CE-ubuntu24.04-r3: replace the container with this image on the same volumes, started with `--hostname` set to the old container's hostname (read it with `docker inspect -f '{{.Config.Hostname}}' <old-container>` before removing it); a container with another hostname starts an empty broker.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `rabbitmq` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Known default credential (upstream behaviour, kept):** `guest` / `guest` — RabbitMQ's built-in default user; the image sets loopback_users.guest = false, so it is accepted from any address, including through the published ports. Change it before exposing the service.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:3947b034200ad4c31a876671d7e2c5d1cb3c3c86613edccebe493dc2219f88a1`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /metrics` (200), `GET /metrics/per-object` (200), `GET /` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Ships a known default credential (guest) [`RSD-rabbitmq-4c2af6e4fa`]
- **low** (ReadyStack package): Docker Hub README: 'a replicated queue keeps the orders safe if a broker node fails' is not possible on a one-node image (RSD-rabbitmq-7c6086743d). [`RSD-rabbitmq-284b74b887`] (carried from `4.4.0-CE-ubuntu24.04-r5`, recorded there as `RSD-rabbitmq-468fad0515`)
- **low** (ReadyStack package): Docker Hub README: The problem named by the open RSD-rabbitmq-7c6086743d stands: the README still advertises MQTT and STOMP, which the image does not enable. [`RSD-rabbitmq-600a644139`] (carried from `4.4.0-CE-ubuntu24.04-r5`, recorded there as `RSD-rabbitmq-27c6925d6c`)
- **low** (ReadyStack package): Security report: Directly follows the known default credential and reads as 'no defaults exist'. [`RSD-rabbitmq-c4a54399ff`] (carried from `4.3.6-CE-ubuntu24.04-r1`, recorded there as `RSD-rabbitmq-9192285099`)

## Defects fixed

- 23 problems found before release and fixed before it shipped (23 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

