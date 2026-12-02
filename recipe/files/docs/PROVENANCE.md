# Provenance — RabbitMQ (`4.4.1-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/rabbitmq/rabbitmq-server
- Revision built: `v4.4.1` (commit `aa914c53d2f40f4be3d3a8738d0d5018ea1537e4`)
- Source tree: `e8c52034fe5a90bae604a9185692261bfc80c4399f45cd764c63b273af1356c7` over 3727 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-erlang`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796194274` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r3` — index digest `sha256:583e2f2d7e0b99bc2cf76c0cfde82068e3f8a6946c93c3e57c7ce890a5f1d15c` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:cdd802ee9c0037baab80e507fb25ce2c4d2e6812ffbb0552feeb669338b4b855` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/rabbitmq:4.4.1-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 30 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 4, image digests 3, language runtimes and toolchains 2, dependency versions readystack sets 3, pins in the kit's dockerfiles 8, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-rabbitmq-4.4.1-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/rabbitmq/trail/4.4.1-CE-ubuntu24.04-r3.

