# Contributing to mcp-firewall

## Prerequisites

- Go 1.25 or newer (CI uses Go 1.26.5)
- Git 2.x
- Docker or Podman for the production image checks

## Development checks

```bash
go mod verify
gofmt -s -w .
go test -race -count=1 ./...
go vet ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.3.0 ./...
go run github.com/securego/gosec/v2/cmd/gosec@v2.28.0 -severity medium -confidence medium ./...
```

Validate any changed policy with `go run . validate -policy FILE`. Add regression tests
for parser, authorization, path, audit, rate-limit, and concurrency changes. Do not commit
tokens, private keys, audit logs, customer MCP requests, or scanner scratch data.

Open focused pull requests against `main`. CI must pass and security-sensitive behavior
should be explained in the pull-request description. Report vulnerabilities using
[SECURITY.md](SECURITY.md), never a public issue.
