# healthgate

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/healthgate/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/healthgate/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Синтетичний мережевий монітор (HTTP, TCP, DNS) та експортер метрик Prometheus (`/metrics`, `/healthz`) на **Go**.

## Ключові особливості

- **Чітка структура на Go** — основні компоненти зосереджені в `Dockerfile`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Клієнт / Цілі] --> CORE[Основні пакети Go]
    CORE --> OUT[Метрики / Вивід]
```

## Структура проєкту

```text
Dockerfile
config.example.yaml
go.mod
go.sum
main.go
pkg/ (metrics, probe)
```

## Швидкий старт

```bash
go build ./...
```

### Docker

```bash
docker build -t healthgate .
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
