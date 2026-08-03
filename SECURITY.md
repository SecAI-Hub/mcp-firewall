# Security policy

## Reporting a vulnerability

Please use a private [GitHub Security Advisory](https://github.com/SecAI-Hub/mcp-firewall/security/advisories/new).
Do not include vulnerabilities, credentials, audit records, customer requests, or
proof-of-concept exploit details in a public issue.

Include the affected version or commit, impact, reproduction steps, relevant deployment
details, and a minimal redacted proof of concept. Reporters can normally expect an
acknowledgement within 48 hours and an initial severity assessment within five business
days. Disclosure will be coordinated with the reporter after a fix is available.

## Supported versions

| Version | Supported |
|---|---|
| Latest release and `main` | Yes |
| Older pre-release builds | No |

## Security model

- The service starts only with distinct valid file-backed service and administrative bearer
  credentials; all endpoints except `/health` require one, and state-clearing/reload routes
  require the administrative role.
- Policies are strict, bounded, versioned, and deny by default.
- Server-issued sessions and one-time audit-bound receipts protect the evaluation/completion
  transition; successful completion, not evaluation, propagates taint.
- Audit history is hash-chained, validated at startup, identity/mode/link/size checked on every
  append, synced on write, default-redacted, and fails closed.
- Signing keys are file-backed, owner-only, and never accepted through environment text.
- The listener is loopback-only unless remote binding is explicitly enabled.
- The service decides whether an MCP operation is allowed; the caller remains responsible
  for enforcing that decision and securely executing the exact evaluated request.

See [THREAT_MODEL.md](THREAT_MODEL.md) and [SECURITY_AUDIT.md](SECURITY_AUDIT.md) for
boundaries, mitigations, and residual risk.
