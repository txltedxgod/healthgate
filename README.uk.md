# healthgate

[English](README.md) · [Українська](README.uk.md)

Синтетичний мережевий монітор (HTTP, TCP, DNS) та експортер метрик Prometheus (`/metrics`, `/healthz`) на **Go**.

---

## Швидкий старт

```bash
cp config.example.yaml config.yaml
go run main.go -config=config.yaml -listen=:9115
```

### Docker

```bash
docker build -t healthgate .
docker run -d -p 9115:9115 -v $(pwd)/config.yaml:/etc/healthgate/config.yaml healthgate
```

## Тестування

```bash
go vet ./...
go test -v -race ./...
```

## Ліцензія

[MIT](LICENSE)
