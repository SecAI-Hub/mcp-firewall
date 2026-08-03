# Security and production-readiness audit

Audit date: 2026-08-02

## Scope and method

This review covered MCP policy evaluation, global and taint rules, path controls,
authentication, request handling, rate limiting, signing, audit-chain durability,
container/systemd deployment, CI/release workflows, tests, dependencies, and
documentation. It combined manual threat-oriented review with race-enabled tests,
`go vet`, `govulncheck`, secret scanning, dependency/misconfiguration scanning, and
container builds. It is a point-in-time engineering audit, not a formal certification.

## Findings addressed

| Severity | Finding | Remediation |
|---|---|---|
| Critical | Service authentication could be omitted or supplied as a secret environment value, leaving sensitive routes exposed. | Every endpoint except `/health` now requires a bounded file-backed bearer credential and startup fails closed; remote binding is an explicit opt-in. |
| Critical | Server/tool rate limits and the global `server_trust` condition were parsed but not enforced. | Concurrency-safe per-server and per-tool token buckets are enforced, and trust predicates participate in global-rule matching. |
| Critical | Path allowlists relied on lexical comparison and could mishandle traversal, missing arguments, prefix lookalikes, and symlink escapes. | Paths are required when a restriction exists and pass absolute-path, decoding, null/confusable, boundary-safe containment, and deepest-existing-prefix symlink checks. |
| High | Policy reload updated mutable shared state and could race with requests or change audit configuration unsafely. | A complete validated runtime is atomically swapped; audit configuration changes require restart and no partial policy becomes visible. |
| High | Audit state restarted at an empty chain, writes were not durable, and raw request fields could expose secrets. | Startup validates and resumes the complete bounded on-disk chain; writes are complete and synced, failures become fail-closed, identifiers are hashed, and arguments/resources are redacted or summarized. |
| High | Signing keys could be sourced from environment state and key generation could overwrite or print sensitive material. | Ed25519 keys are read only from bounded non-symlink owner-only files; key generation uses exclusive creation, cleanup, sync, and never prints private material. |
| High | Request shapes, batch counts, identifiers, nested arguments, and session state were insufficiently bounded. | Strict single-value JSON limits, 1–100 batch bounds, identifier/value/map limits, and a 10,000-entry/24-hour taint-state bound are enforced. |
| Critical | Raw resource glob matching could authorize percent-encoded traversal, and a broad allow could shadow a deny. | Resource URIs and policy bases are repeatedly percent-decoded with strict bounds, canonicalized by scheme/authority/path, matched by path-segment containment, and evaluated with deny precedence. |
| Critical | Caller-chosen session IDs, unprivileged taint clearing, and evaluation-time taint enabled cross-session or pre-execution state manipulation. | The HTTP path issues unpredictable authenticated server-bound sessions, atomically accounts batch calls, reserves state deletion/reload/revocation for a separate admin credential, and applies taint only after an authenticated successful completion. |
| Critical | Signed decisions were replayable and were not bound to policy, audience, key, durable audit state, expiry, or batch position. | Short-lived Ed25519 receipts now bind all of those claims plus a 256-bit nonce and exact request digest; the completion path reserves, durably audits, then consumes each nonce once, releasing it if audit persistence fails and recovering unexpired consumed-nonce hashes from the validated chain after restart. |
| High | Audit descriptors could detach from their configured path after startup, hard links and broader modes were accepted, and growth was unbounded. | Startup and every append enforce path/descriptor identity, one hard link, exact mode 0600, regular-file status, complete records, fsync, and a 256 MiB hard cap; boundary sanitization is default, recursive across represented request/decision collections, and bounded. |
| Medium | Several endpoints accepted unintended methods or returned internal reload details, while fixed bearer roles lacked per-caller attribution and administrators could use service endpoints. | Exact methods, security/no-store headers, generic reload errors, and bounded session path identifiers are enforced. Strict local credential identities now carry explicit evaluator/observer/isolated-administrator roles into audit events; administrator credentials cannot evaluate or observe. |
| Medium | Build, release, container, and service-hardening assets were incomplete. | Immutable-pinned CI/release workflows, vulnerability/secret/image gates, a digest-pinned non-root image, systemd unit, seccomp profile, signed artifacts, checksums, and provenance are now included. |

## Remaining risks and recommendations

- The firewall returns decisions but does not execute MCP operations. The integration must
  reject every denial and require a separate trusted workflow for `require-approval`.
- The HTTP decision and completion paths now enforce server-issued session binding and
  one-time receipts. The external executor must still execute the exact request represented
  by the receipt request digest and report completion truthfully.
- Filesystem contents may change between a policy decision and use. Execute through a
  descriptor-rooted sandbox and bind the approved request to the operation.
- Scoped credentials provide local audited identities and isolated roles, but long-lived bearer
  secrets do not prove tenant/workload identity. Use short-lived workload identity or an
  identity-aware TLS/mTLS proxy for cross-host and multi-user use.
- Rate and taint state are process-local and reset on restart. Add a trusted shared store
  and coordinated limits before clustered deployment.
- Completion writes its durable audit event before committing the nonce and mutating in-memory
  taint. A process crash in that narrow interval can leave an audited completion whose taint was
  lost with other process-local state; use a transactional durable taint store before clustering
  or when crash-consistent flow labels are mandatory.
- The policy's prompt-injection regular expressions are defense-in-depth heuristics, not a
  reliable semantic detector. Do not treat their absence of a match as proof of safety.
- Secret scanning/push protection, Dependabot security updates, and a baseline main-integrity
  ruleset are enabled. Required PR/status/reviewer gates and protected release environments
  still need an independently approved repository ruleset.

## Validation evidence

The audited worktree's 99 top-level tests passed `go test -race -count=1 ./...`,
`go vet ./...`, `go mod verify`, `govulncheck@v1.3.0`, and medium-or-higher
`gosec@v2.28.0` under Go 1.26.5. Gitleaks 8.30.1
reported no worktree leaks and no unreviewed history leaks; two synthetic API-key
strings in the initial redaction tests are excluded by exact historical
fingerprints in `.gitleaksignore`. Trivy 0.70.0 reported no High/Critical source,
dependency, container, or image findings under the committed CI policy. All
YAML/JSON parsed, Actionlint 1.7.7 accepted both workflows, every workflow action
was full-SHA pinned, and releases now require an annotated strict-SemVer tag whose exact
target is on `main` and has a successful CI run before any artifact job starts. Release
images use a tested, collision-free SemVer-to-OCI mapping and an immutable full-commit tag.
The non-root read-only image passed
a loopback host-port health, authentication, server-issued-session, signed evaluation,
one-time completion/replay, post-execution taint, admin-role, reload, audit-chain, CA-bundle,
and seccomp smoke test. Fedora 44's `systemd-analyze verify` accepted the supplied
`LoadCredential=` service unit; the same gosec, Actionlint/pin, Fedora, source/image scan,
and hardened host-port smoke gates are represented in CI.

## Release gate

Before each release, run the committed CI workflow, review scanner findings, test policy
reload and audit-chain recovery/failure, exercise key rotation, verify runtime limits, and
verify published checksums, Sigstore signatures, provenance, and container digests.
Qualify the supplied systemd and seccomp controls on each target Fedora/RHEL release.
