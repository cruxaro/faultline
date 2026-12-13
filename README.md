<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./site/assets/wordmark-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="./site/assets/wordmark-dark.svg">
  <img src="./site/assets/wordmark-dark.svg" alt="Faultline" width="176">
</picture>

Faultline is a local-first Go CLI for scheduling bounded HTTP deliveries against literal loopback targets and verifying business state with typed assertions.

## Source installation

Use Go 1.25 or later. Sign in to GitHub CLI with access to the private repository.

```sh
gh repo clone cruxaro/faultline -- --branch v0.1.0
cd faultline
go install ./cmd/faultline
faultline version
```

Put `GOBIN` on PATH, or the `bin` directory of the first `GOPATH` entry when `GOBIN` is unset. The Go installation contains the executable. The [repository checkout guide](docs/quickstart.md#repository-checkout) covers building and running the examples from source. macOS standalone archives are excluded pending Developer ID signing and notarization.

## Historical standalone archives

The original v0.1.0 Linux and Windows downloads are listed in the [release verification record](docs/release.md#verify-and-use-a-standalone-archive). Use the source installation above for a fresh copy.

## Try duplicate delivery

Start the bundled backend in one terminal.

```sh
faultline demo --mode fixed --port 8082
```

From a repository checkout or extracted archive, run the [duplicate delivery scenario](examples/duplicate-fixed.yaml) in a second terminal. For a Go-only installation, save the scenario as `examples/duplicate-fixed.yaml` first.

```sh
faultline run examples/duplicate-fixed.yaml
```

Use `./faultline` or `.\faultline.exe` when running the executable from the current directory. On a fresh demo, Faultline delivers the event twice, verifies that exactly one order exists, and reports `PASS` with exit code 0. Stop the demo with Ctrl+C.

## Documentation and security

- [Quickstart](docs/quickstart.md) covers concurrent duplicate delivery and the bundled examples.
- [CLI](docs/cli.md), [architecture](docs/architecture.md), and [reports, replay, and inspector](docs/reporting.md) describe the command and data contracts.
- [Security policy](SECURITY.md) covers reporting and trust boundaries. Faultline connects only to literal loopback addresses. Use an isolated service you control, since local services can reach external systems or change real state. Reports are unauthenticated.

[Contributing](CONTRIBUTING.md) · [Apache License 2.0](LICENSE)
