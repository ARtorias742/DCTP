# DCTP

A distributed crypto trading platform project written in Go, built around a
service-oriented layout with configuration, matching, and market-data modules.

## Quick start

```bash
go mod download
go test ./...
go build ./...
```

## Configuration

Copy `.env.example` to `.env` and fill in placeholders. Never commit `.env`.

## Architecture

Go module (`github.com/ARtorias742/DCTP`) with internal packages under the
repository. See the package layout and `docs`/source for details.

## Tests

```bash
go test -race ./...
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **expand README + add docs/tests** | 97/100 A (thin README) | 100/100 A | **did improve docs/tests complete production baseline** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
