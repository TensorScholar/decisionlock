# decisionlock

DecisionLock is a default-deny MCP execution proxy that checks Ed25519 receipts, canonical argument digests, and single-use SQLite nonces before dispatching an agent tool call. It resolves environment secrets late at dispatch (never writing them to SQLite) and uses lease-fenced reconciliation to resolve `UNKNOWN` transport drops without duplicate side effects.

Case study: https://muhammad-atashi.pages.dev/work/decisionlock | Release: `v0.2.0rc4` (MIT, Python 3.11+, PyPI `decisionlock`)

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

## Benchmarks & Scope

- **Test and static checks (`make check`):** `ruff`, `mypy --strict` (105 source files), `coverage` (82%), 23 JSON schemas, and security/release checks pass with `865 passed, 3 skipped` locally (`839 passed, 3 skipped` on pinned `7a9131f` CI baseline).
- **Local WAL overhead (`benchmarks/benchmark-results.json`):** Single-process temporary SQLite WAL benchmark across 5,000 runs measures `0.118 ms` median Policy v2 overhead (`0.147 ms` p95) and `0.146 ms` median Ed25519 receipt verification.

Limits: DecisionLock runs on single-host, multi-process SQLite and only governs traffic routed through its MCP adapters (`decisionlock-mcp-http`, `decisionlock mcp-proxy-v2`). Single-use admission is not exactly-once external execution, static env secrets cannot be attenuated or revoked upstream, and it is not an IdP, vault, SIEM, or general sandbox. Production certification, third-party penetration testing, soak testing, and outperforming a competent baseline are not claimed (both arms recorded zero integrity violations in the preregistered study; see `docs/research/FREEZE_V2_RESULT_ADJUDICATION.md`).

## Layout

```text
src/decisionlock/engine/    # Policy v2 evaluation, Ed25519 receipts, execution/nonce guards, field integrity
src/decisionlock/adapters/  # MCP stdio/Streamable HTTP gateways, broker, crypto, SQLite & evidence bundles
src/decisionlock/cli/       # CLI commands (decisionlock, decisionlock-mcp-http, reconcile workers)
schemas/ · benchmarks/      # 23 generated JSON schemas and local WAL Policy v2 benchmark artifacts
tests/ · scripts/           # Test suites (865 passed, 3 skipped), schema and static security checks
```

License: [MIT](LICENSE) | Docs: [architecture](docs/architecture.md) · [limitations](docs/limitations.md) · [project status](docs/project-status.md)
