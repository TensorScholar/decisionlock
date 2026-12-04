<h1 align="center">decisionlock</h1>

<p align="center">
  <strong>Stop double-refunds and over-scoped credentials on side-effecting MCP calls.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/decisionlock/"><img alt="PyPI" src="https://img.shields.io/pypi/v/decisionlock.svg"></a>
  <a href="https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml"><img alt="Validation" src="https://img.shields.io/github/actions/workflow/status/TensorScholar/decisionlock/self-hosted-validation.yml.svg?branch=main&amp;label=Validation"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-64748b"></a>
</p>

An MCP tool issues a refund, the provider commits it, and the response drops mid-flight. A blind retry pays the refund twice—and a broad, ambient API key lets any mutated argument ride along.

### Why not an MCP gateway or idempotency keys?

A policy gateway decides *which tools* an agent may call before dispatch. It does not stop an agent from reusing a broad secret it already holds, detect argument drift between authorization and execution, or tell you whether a timed-out refund actually committed.

**DecisionLock** closes that execution gap: every live call is re-checked against an Ed25519-signed decision digest and credential ceiling, admitted once via a single-use nonce, and held at `UNKNOWN` on transport loss until provider reconciliation confirms what happened.

## Quickstart

Run the built-in local demo straight from PyPI—no repo clone or API key needed:

```bash
python -m pip install decisionlock
decisionlock demo
cat .decisionlock/demo/results.json
decisionlock evidence-verify .decisionlock/demo/evidence
```

```text
Created meeting-ready demo at .decisionlock/demo
{
  "happy_path": "authorized",
  "argument_mutation": "execution.arguments_digest_mismatch",
  "excessive_scope": "credential.scope_exceeds_decision",
  "replay": "decision_receipt.replayed",
  "audit": [true, 7, "...", null]
}
{
  "ok": true,
  "checked_artifacts": 4,
  "signature_verified": false
}
```

### Full Streamable HTTP & lost-response refund harness

To exercise `decisionlock-mcp-http` and `decisionlock-reconcile-worker` end-to-end against a local fake provider (kept in `examples/harness/`, not packaged in the wheel):

```bash
git clone https://github.com/TensorScholar/decisionlock.git
cd decisionlock
python -m pip install 'decisionlock[http]'
python examples/harness/run_demo.py
```

```text
== A. Argument mutation is blocked
   PASS tampered amount refused with execution.arguments_digest_mismatch ...
== Credential handling
   PASS secret never written to any durable sqlite state
== E. Ambiguous effect stays UNKNOWN and is not retried
   PASS gateway refuses to guess (code -32004, retry_safe false) ...
== F. Reconcile-before-retry via the provider status tool
   PASS resolution is confirmed_succeeded at PROVIDER_VERIFIED trust ...
   PASS reconciliation did not redispatch -- still exactly 2 refunds -- 2
== Summary
   passed: 28   failed: 0
```

## How a protected call executes

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-light.svg">
    <img alt="DecisionLock pipeline: normalize intent, bind authority, guard dispatch, then record and reconcile the result" src="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-light.svg" width="820">
  </picture>
</p>

1. **Normalize & sign** — Protected adapters bind the tool schema, hash the canonical intent, and mint a default-deny Ed25519 receipt carrying the digest, expiry window, and optional credential ceiling.
2. **Resolve secrets late** — `decisionlock-mcp-http` persists the external-effect binding first, then reads the configured environment secret immediately before upstream dispatch so secrets never hit SQLite.
3. **Admit once** — The executor re-evaluates policy, recomputes the live digest, checks the grant, and atomically claims the single-use nonce.
4. **Reconcile instead of guessing** — Ambiguous transport failures stay `UNKNOWN` and never auto-retry; trusted provider-status adapters resolve them under durable leases and fencing, emitting offline-verifiable evidence bundles.

## CLI surfaces

| Command | Role |
| --- | --- |
| `decisionlock init` / `demo` | Create local keys, policy, fixtures, and state (`--help` for flags). |
| `decisionlock explain` / `simulate` | Evaluate Policy v2 without minting authority or calling a provider. |
| `decisionlock authorize` | Issue a signed decision receipt (does not dispatch). |
| `decisionlock-mcp-http` | Protected Streamable HTTP proxy for credential ceilings, effect binding, and env-backed secrets. |
| `decisionlock mcp-proxy-v2` | Protected stdio proxy for calls without credential ceilings. |
| `decisionlock verify-execution` | Preflight validation only (does not execute or consume the nonce). |
| `decisionlock evidence-build` / `evidence-verify` | Build and verify portable evidence bundles offline. |
| `decisionlock-reconcile` / `decisionlock-reconcile-worker` | Reconcile `UNKNOWN` calls via provider-status adapters with leases and fencing. |
| `decisionlock reconcile-execution` | Reconcile local evidence files (cannot assert provider-verified terminal outcomes). |
| `decisionlock mcp-posture` | Scan supplied MCP config files for unguarded bypass routes. |

## Documentation

[Architecture](docs/architecture.md) · [FAQ](docs/FAQ.md) · [Product boundary](docs/product-boundary.md) · [Credential contract](docs/credential-contract.md) · [Deployment](docs/production-deployment.md) · [Limitations](docs/limitations.md) · [Project status](docs/project-status.md)

## Current Scope

`v0.2.0rc4` is an engineering-validated release candidate, not a production-certified release; automated validation currently covers a single self-hosted macOS / Python 3.12 configuration (see [project status](docs/project-status.md)).

The runtime boundary is single-host, multi-process local SQLite covering traffic routed through protected adapters. Single-use dispatch admission is not exactly-once external execution; static environment secrets cannot be attenuated into narrower provider tokens (no native token minting or upstream revocation); and independent penetration testing, soak testing, and production pilots have not been conducted. A preregistered comparative study recorded zero integrity violations in both guarded and baseline arms (with higher latency overhead when guarded), so this repo makes no empirical claim of outperforming a competent baseline—read the [study adjudication](docs/research/FREEZE_V2_RESULT_ADJUDICATION.md) before citing it comparatively.

Part of the [TensorScholar](https://github.com/TensorScholar) stack. Licensed under [MIT](LICENSE).
