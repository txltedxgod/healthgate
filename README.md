# healthgate

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/healthgate/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/healthgate/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

- **HTTP/S Probing:** Measures status codes and roundtrip latency without following arbitrary redirects.

## Highlights

- **Focused Go codebase** — structured around `Dockerfile`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Client / Targets] --> CORE[Core Go Packages]
    CORE --> OUT[Metrics / Output]
```

## Project layout

```text
Dockerfile
config.example.yaml
go.mod
go.sum
main.go
pkg/ (metrics, probe)
```

## Quick start

```bash
go build ./...
```

### Docker

```bash
docker build -t healthgate .
```

## Testing

```bash
go vet ./...
go test -v -race ./...
```

## License

[MIT](LICENSE)
