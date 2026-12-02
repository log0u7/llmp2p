# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.3] - 2026-12-01

### Fixed

- Security: pion/dtls v3.1.13 (CVE-2026-135388 CRITICAL, DTLS
  denial-of-service) and golang.org/x/net v0.63.0 (CVE-2026-78661 HIGH,
  html denial-of-service). The container image llmp2p v0.4.3-r1 packages
  this release (the scan-blocking fixed).

## [0.4.2] - 2026-10-21

### Fixed

- Security: Go toolchain 1.26.10, clearing GO-2026-6809 (crypto/x509
  intermediate certificate distrust).
- README: the container image registry is public (no login or deploy token),
  image examples and cosign verification target v0.4.1, and the Go and status
  references no longer lag behind `go.mod` and the latest release.

## [0.4.1] - 2026-10-19

### Fixed

- Security: `go.opentelemetry.io/otel` 1.42.0, clearing the CVE-2026-29181 and
  CVE-2026-41178 findings (baggage-parsing denial of service).

## [0.4.0] - 2026-10-14

### Added

- Container image: multi-arch (`linux/amd64` + `linux/arm64`) `FROM scratch`
  image of `llmp2pd` (+ `llmp2p` CLI), published from the
  `6admin.io/docker/llmp2p` GitLab image project to
  `registry.gitlab.com/6admin.io/docker/llmp2p/llmp2p`. Built from the pinned
  GitHub release source, nonroot (65532), CA bundle included, store on the
  `/data` volume, keyless cosign-signed release tags.
- README: container image section (registry, tags, `cosign verify`, link to
  the GitLab runbook) and bare-metal service instructions (systemd unit,
  launchd, NSSM).

### Changed

- Dependencies: `github.com/anacrolix/dht/v2` 2.24.0 (Dependabot #4).
- CI: `actions/checkout` v7.0.1, `actions/setup-go` v7.0.0,
  `gitleaks/gitleaks-action` v3 (Dependabot #1-#3).

### Fixed

- Security: `golang.org/x/net` 0.60.0 + Go toolchain 1.26.9, clearing the
  GO-2026-6617 finding (http2, reachable through cobra/std paths) (#5).

## [0.3.2] - 2026-09-21

### Added

- `llmp2pd` now accepts `--flag=value` (stdlib flag parsing).

### Changed

- `llmp2pd` fails fast on unknown flags (usage + exit 2) instead of
  silently ignoring them.
- Version injection unified in `internal/version`: one `-ldflags` line
  for both binaries (`LDFLAGS_DAEMON` is gone).

## [0.3.1] - 2026-09-21

### Added

- Public index entry: `aladar/TinyLLama-v0-GGUF` (revision pinned
  `5699fe3c10da2ad397d774b0215fccefd1c6966d`), verified end-to-end from a
  fresh store using this repository as bootstrap origin.

### Removed

Second over-engineering pass (behavior-preserving; counter-analysis
rejected the findings whose collapse would change semantics):

- `pull.mustSHA` helper inlined at its single call site (the digest
  cannot fail on a freshly parsed manifest).
- Dead re-normalization of `pull.Options.HF` inside `pullHTTP` (the
  client is now passed down from `Run`).
- `cli.DefaultDaemonURL` derived from `daemon.DefaultAddr`: one
  definition of the daemon's default address.
- `Engine.ListenPort`/`listenPort` wrapper split collapsed to one
  method.
- Redundant `go vet` step in CI (golangci-lint's govet covers it).
- Test residues: discarded `_ =` assignments (mBytes, modelDir, priv,
  posted), duplicated DHT bind helpers, and the signal-cancel test
  moved to a `//go:build !windows` file so `go test` compiles on
  windows (syscall.Kill does not exist there).

### Removed

Over-engineering cleanup (behavior-preserving; a characterization test
suite pins the observable contracts that must not change):

- `hf.Client.Download`: test-only streaming download, production uses
  `DownloadFile` (resume + checksum) exclusively.
- `Store.Manifests`: test-only manifest listing.
- `Engine.PullTorrentFile`: test-only `.torrent`-file leech path;
  production pull is magnet-only (`PrepareMagnet`/`PullMagnet`).
- `Manifest.FileByPath`: test-only lookup helper.
- `manifest.ErrWrongInfoHash`: exported sentinel with zero references.
- `index.Entry.AddedBy` JSON field: never populated, was omitted from
  every serialized entry (published index.json is byte-identical).
- `engine.Config.NoUpload` and `engine.Config.Debug`: never set by any
  caller; the client ran with the same upstream defaults.
- Makefile targets `race` and `vet` (dead; `make test` now runs with
  `-race` matching CI).
- Internal cleanups: always-nil enqueue error return and its dead 500
  branch, duplicate `writeJSON` helper, hand-rolled signal context and
  trailing-slash trimming replaced by `signal.NotifyContext` and
  `strings.TrimRight`, hand-rolled test sort/uppercase helpers replaced
  by `slices.SortFunc` and `strings.ToUpper`.

### Added

- Characterization (failsafe) tests pinning: the pull summary output
  format (human and JSON), the daemon JSON API content type, the
  `POST /api/v1/pulls` 202 snapshot shape, the default pull template
  `NoLock` semantics, the seed SIGINT/SIGTERM cancel contract, the
  published index.json entry schema, and the two distinct hex
  validation contracts (store paths lowercase-only vs CLI swarm keys
  case-insensitive).

## [0.3.0] - 2026-09-06

### Added

- Embedded manifests in DHT records: canonical manifest JSON up to the BEP
  44 cap (700 bytes) travels inside the signed record and is digest-checked
  on decode, so `--dht` pulls can run without any HTTPS origin.
- Private swarm mode: `pull --swarm-key <hex|@file>` enables DHT-only
  discovery under the shared publisher key, ignores bootstrap origins and
  disables the Hub fallback (a pull that cannot obtain the manifest fails
  loudly instead of leaking to the Hub).
- `pull.Options.NoHTTPFallback` for library callers mirroring the private
  swarm semantics.
- Audit report: docs/audits/2026-09-06.md (verified findings, fixes, and the
  observations rejected with reasons).

### Fixed

Security and quality audit of v0.2.0 (docs/audits/2026-09-06.md):
- Manifest file paths are validated at parse time and before `Create`
  touches the filesystem: traversal (`..`), absolute, backslash and
  control-character paths are rejected.
- The daemon's `/metrics` renderer no longer reads the live pull-counters
  map while job-completion goroutines mutate it (data race, race-tested).
- `POST /api/v1/pulls` rejects bodies larger than 64 KiB instead of
  buffering unbounded input.
- Delegated pull jobs are bounded by a 2 h timeout: a stalled transfer
  cannot wedge the sequential queue forever.
- `llmp2pd` handles SIGTERM (the systemd default) and shuts down gracefully.
- `llmp2pd` receives the release version via ldflags: `--version` and the
  status endpoint no longer report 0.0.0.

## [0.2.0] - 2026-09-06

### Added

- BEP 44 mutable DHT records for swarm discovery (`pull --dht
  --allowed-signers <keys>`, ADR-0008): the manifest pointer (infohash,
  manifest sha256, revision, size) is a signed record addressed by the
  publisher's ed25519 key, so discovery no longer requires the bootstrap
  index. Manifest bytes keep flowing over HTTPS origins and keep their
  sidecar verification; publication after a pull is best-effort and needs
  `llmp2p keygen`.
- `pull --allowed-signers`: the previously documented but missing flag is
  now real; it drives both manifest sidecar verification and DHT record
  addressing.

## [0.1.1] - 2026-09-06

### Changed

- Test suite hardened: every internal package now sits at or above 80%
  coverage (pull 83%, store 92%, engine 90%, daemon 85%, hf 88%), and the
  CLI gained an end-to-end smoke suite driving the real cobra root against
  temporary stores, fake Hub/daemon servers, and a fake ollama binary.

### Fixed

- hf: the byte count reported by a download that the server answered with a
  full 200 response despite a resume Range request no longer double-counts
  the pre-existing offset.

## [0.1.0] - 2026-09-02

### Added

- Daemon pull delegation: `POST /api/v1/pulls` job queue; the CLI detects a
  running daemon automatically and polls the job.
- Prometheus metrics: `GET /metrics` on the daemon.
- ed25519 signed manifests: `llmp2p keygen`, signature sidecars, and
  `pull --allowed-signers`.

### Fixed

- Pull-job responses encoded the live job while the runner mutated it (caught
  by the race detector); handlers now serve snapshots.

## [0.0.1] - 2026-09-01

### Added

- `llmp2p remove <ref>`: delete a model from the store (files, torrent,
  manifest, local index entry) with a size-aware confirmation prompt.
- `llmp2p verify <ref>`: re-hash a stored model against its manifest, human
  or JSON output.
- Pull progress: self-rewriting swarm line (percent, bytes, peers) and a
  fetched-file counter for the HTTP fallback.
- Prebuilt binaries attached to GitHub Releases: llmp2p + llmp2pd for
  linux/amd64+arm64, darwin/amd64+arm64, windows/amd64.
- Service units: systemd user service, macOS LaunchAgent, NSSM script for
  Windows ([deploy/](deploy/)).
- Platform-appropriate default store dir: XDG on Linux, Application Support
  on macOS, LOCALAPPDATA on Windows.
- mise-based dev environment ([mise.toml](mise.toml)): go, golangci-lint and
  gitleaks pinned to the versions CI uses.
- `govulncheck` CI job, Dependabot (go modules + actions), SECURITY.md,
  .editorconfig, actions pinned to commit SHAs, main branch protected
  against force pushes.

### Changed

- README reworked: badges, mermaid diagrams, GitHub-compatible mermaid
  syntax, mutually exclusive install paths.
- GitHub Release workflow creates releases with generated notes.

### Fixed

- Corrupted cached files now trigger a transparent re-pull instead of a hard
  error.
- Bumped the Go toolchain to 1.25.14 and the vulnerable modules
  (x/net, gorilla/websocket, pion/dtls, pion/stun): govulncheck reports zero
  reachable vulnerabilities.

## [0.0.0] - 2026-09-01

Initial experimental release.

### Added

- `llmp2p pull <hf:owner/repo[@rev][#/path]>`: pull a model repository through a
  BitTorrent swarm with automatic HTTPS fallback to the Hub, resume support, and
  end-to-end sha256 verification.
- `llmp2p seed`: seed a stored model or a standalone `.torrent` until interrupted.
- `llmp2p import`: register a downloaded GGUF into Ollama via a generated Modelfile
  (rejects split-shard GGUF with an explicit error).
- `llmp2p list`: list stored models (human or JSON output).
- `llmp2pd`: background seeder with loopback status API (`/api/v1/status`,
  `/api/v1/models`, `/api/v1/torrents`).
- `llmp2p/v1` content-addressed manifest schema pinning revision, per-file sha256,
  and the v1 torrent infohash.
- Bootstrap index discovery over ordered HTTPS origins with strict entry validation.
- Local index publication: every pulled model becomes discoverable and seedable.
- Documentation set (Diataxis layout) and ADRs (MADR).
- CI: go vet, race tests, golangci-lint, gitleaks; pre-commit gitleaks hook.

[Unreleased]: https://github.com/log0u7/llmp2p/compare/v0.4.2...HEAD
[0.4.2]: https://github.com/log0u7/llmp2p/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/log0u7/llmp2p/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/log0u7/llmp2p/compare/v0.3.2...v0.4.0
[0.3.0]: https://github.com/log0u7/llmp2p/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/log0u7/llmp2p/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/log0u7/llmp2p/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/log0u7/llmp2p/compare/v0.0.1...v0.1.0
[0.0.1]: https://github.com/log0u7/llmp2p/compare/v0.0.0...v0.0.1
[0.0.0]: https://github.com/log0u7/llmp2p/releases/tag/v0.0.0


