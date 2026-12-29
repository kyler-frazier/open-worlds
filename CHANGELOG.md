# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Players can join Minecraft 26.4 worlds. The egress filter refused
  `discovery.minecraftservices.com`, which 26.4 needs to find Mojang's login
  services, and the client reported "Invalid session".

### Security

- mc-router is 1.59.0, fixing GHSA-3v3x-36mw-ch4r: metric labels taken from
  clients could run it out of memory, an unauthenticated denial of service on
  the Minecraft port.

## [0.2.0] - 2026-12-26

### Added

- A release publishes the stack's own images to
  `ghcr.io/kyler-frazier/open-worlds-*`, and `make pull` runs one without
  building.

### Changed

- Locally built images are all named `open-worlds-*`; `egress-exporter`,
  `dns-observer`, `pal-waker` and `mc-offline-placeholder` were not. Run
  `make build` before `make up` when updating.
- The Minecraft server image is `itzg/minecraft-server` 2026.12.0. Each Minecraft
  world reinstalls on its next start.

### Fixed

- The edge looks up `api` and `web` again when their addresses change. A
  redeploy that recreated them could leave it answering 502 until restarted.

### Security

- The Docker socket proxy refuses `POST /containers/{id}/exec`. `EXEC: 0` did
  not cover it, so an exec could be created in a world container.
- The Docker socket proxy is `tecnativa/docker-socket-proxy:3.4` (HAProxy
  3.4.10), fixing CVE-2026-78120 and CVE-2026-90678 in HAProxy 3.4.2. Upstream
  no longer publishes version tags.
- mc-router is 1.58.7, fixing GHSA-5gqc-w4w8-ffhj: two small login packets
  could run it out of memory, an unauthenticated denial of service on the
  Minecraft port.
- nginx (edge and web) is 1.31.9, fixing CVE-2026-123007, CVE-2026-123633 and
  the other flaws in the same advisory.

## [0.1.0] - 2026-11-14

### Added

- First public release: the api, worker and world manager, the web UI, and the
  Docker Compose stack for Minecraft and Palworld worlds.

[Unreleased]: https://github.com/kyler-frazier/open-worlds/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/kyler-frazier/open-worlds/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kyler-frazier/open-worlds/releases/tag/v0.1.0
