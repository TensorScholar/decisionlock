# decisionlock

Default-deny MCP execution guard and reconciliation proxy enforcing Ed25519 decision receipts,
canonical argument-digest checks at dispatch, and single-use SQLite nonces that block replays.
Bounds secret exposure via credential ceilings with late environment-secret resolution (never
persisted to SQLite) and resolves `UNKNOWN` transport drops via lease-fenced provider reconciliation.

Case study: https://muhammad-atashi.pages.dev/work/decisionlock · Release: `v0.2.0rc4` (MIT · Python 3.11+ · PyPI `decisionlock`)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/execution-guard-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/execution-guard-light.svg">
  <img alt="DecisionLock execution guard: canonical intent, Ed25519 receipt, late env-secret resolution, single-use SQLite nonce, and lease-fenced reconciliation" src="assets/execution-guard-light.svg" width="880">
</picture>

## Verify

```bash
python -m pip install -e '.[dev,http]'
make check
# Local demo + bundle verify: decisionlock demo && decisionlock evidence-verify .decisionlock/demo/evidence
```

## Measured & Boundaries

- **Validation suite (`make check`):** `ruff`, `mypy --strict` (105 source files), `coverage` (82%),
  23 JSON schemas, and architecture/secret/security/release-metadata checks pass with
  `865 passed, 3 skipped` locally (`839 passed, 3 skipped` on pinned `7a9131f` CI baseline).
- **Synthetic overhead benchmark:** Local single-process temporary SQLite WAL benchmark (5,000 runs,
  `benchmarks/benchmark-results.json`) records `0.118 ms` median Policy v2 overhead (`0.147 ms` p95)
  and `0.146 ms` median Ed25519 receipt verification.
- **Not claimed:** Production certification, independent security/penetration review, soak testing,
  or empirical superiority over a competent baseline (preregistered study recorded zero integrity
  violations in both arms; see `docs/research/FREEZE_V2_RESULT_ADJUDICATION.md`).
- **Scope limit:** Single-host, multi-process local SQLite covering traffic routed through protected
  MCP adapters (`decisionlock-mcp-http`, `decisionlock mcp-proxy-v2`); single-use admission is not
  exactly-once external execution; static env secrets cannot be attenuated/revoked upstream; not an
  IdP, vault, SIEM, or general sandbox.

## Layout

```text
src/decisionlock/engine/    # Policy v2 evaluation, Ed25519 receipts, execution/nonce guards, field integrity
src/decisionlock/adapters/  # MCP stdio/Streamable HTTP gateways, broker, crypto, SQLite & evidence bundles
src/decisionlock/cli/       # CLI commands (decisionlock, decisionlock-mcp-http, reconcile workers)
schemas/ · benchmarks/      # 23 generated JSON schemas and local WAL Policy v2 benchmark artifacts
tests/ · scripts/           # Test suites (865 passed, 3 skipped), schema and static security checks
```

License: [MIT](LICENSE) · Docs: [architecture](docs/architecture.md) · [limitations](docs/limitations.md) · [project status](docs/project-status.md)
