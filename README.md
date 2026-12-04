<h1 align="center">decisionlock</h1>

<p align="center">
  <strong>Decision-bound credential ceilings and execution evidence for high-stakes MCP calls.</strong>
</p>

<p align="center">
  <a href="https://pypi.org/project/decisionlock/"><img alt="PyPI" src="https://img.shields.io/pypi/v/decisionlock.svg"></a>
  <a href="https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml"><img alt="Validation" src="https://img.shields.io/github/actions/workflow/status/TensorScholar/decisionlock/self-hosted-validation.yml.svg?branch=main&amp;label=Validation"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-64748b"></a>
</p>

A provider can commit a refund and lose the response. A blind second attempt can repeat the external effect, while an audit log alone cannot prove which action was authorized. DecisionLock revalidates the live action against a signed decision, binds credential authority to that decision, admits the dispatch once, and keeps an ambiguous outcome at `UNKNOWN` until provider-specific reconciliation supplies evidence.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-light.svg">
    <img alt="DecisionLock pipeline: normalize intent, bind authority, guard dispatch, then record and reconcile the result" src="https://raw.githubusercontent.com/TensorScholar/decisionlock/main/docs/assets/architecture-light.svg" width="820">
  </picture>
</p>

## Run the protected HTTP happy path

The harness is shipped in the source tree, not the wheel. Install the published package with its HTTP extra, then run the harness from a checkout:

```bash
git clone https://github.com/TensorScholar/decisionlock.git
cd decisionlock
python -m pip install 'decisionlock[http]'
python examples/harness/run_demo.py
```

Selected lines from the actual run (ANSI colors omitted):

```text
PASS secret never written to any durable sqlite state
PASS gateway refuses to guess (code -32004, retry_safe false)
PASS resolution is confirmed_succeeded at PROVIDER_VERIFIED trust
passed: 28   failed: 0
```

The driver exercises the real `decisionlock`, `decisionlock-mcp-http`, and reconciliation entrypoints against a local fake provider. It covers argument mutation, receipt replay, an authorized side effect, evidence tampering, a committed refund with a lost response, and reconciliation without redispatch. Generated demo fixtures also use a mock credential broker; this is not a real payment-provider integration.

The fake provider confirms from its own ledger. That is not an external attestation, certification, benchmark, penetration test, or production pilot. See the [harness contract](examples/harness/README.md).

## What the protected path enforces

| Mechanism | Implemented behavior |
| --- | --- |
| Normalized intent | Protected adapters bind the tool schema and canonicalize the proposed action before policy evaluation. |
| Signed decision | Default-deny Policy v2 issues an Ed25519-signed receipt containing the intent digest, validity window, and optional credential ceiling. |
| Late credential resolution | The production HTTP path persists the external-effect binding, then reads the configured environment secret immediately before upstream dispatch. |
| Execution admission | The executor re-evaluates policy, recomputes the live intent digest, validates the grant, and atomically claims the single-use nonce before dispatch. |
| Ambiguous effects | Outcomes become `SUCCEEDED`, `FAILED`, or `UNKNOWN`; `UNKNOWN` remains unresolved until a trusted reconciler appends evidence. |
| Portable evidence | Signed bundles and attestations integrity-protect the supplied authorization and observation artifacts for offline verification. |

Single-use dispatch admission is not exactly-once external execution. Reconciliation does not automatically redispatch, and evidence verification does not independently prove provider business truth.

## CLI and execution surfaces

| Surface | Purpose and boundary |
| --- | --- |
| `decisionlock explain` / `simulate` | Inspect or evaluate policy without issuing authority or executing a provider call. |
| `decisionlock authorize` | Issue a signed decision receipt; does not dispatch the action. |
| `decisionlock init` / `demo` | Create local fixtures, keys, policy, and state for evaluation. |
| `decisionlock-mcp-http` | Canonical protected Streamable HTTP path for credential ceilings, durable effect binding, and environment-backed secrets. |
| `decisionlock mcp-proxy-v2` | Protected stdio for calls **without** a credential ceiling; credential-bound calls are rejected. |
| `decisionlock verify-execution` | Preflight only: does not execute, consume the nonce, or provide replay protection. |
| `decisionlock evidence-build` / `evidence-verify` | Build and verify portable evidence; use signature verification when that assurance is required. |
| `decisionlock-reconcile` / `decisionlock-reconcile-worker` | Reconcile through trusted provider-status adapters with durable leases and fencing; never auto-redispatch. |
| `decisionlock reconcile-execution` | Reconcile local evidence; file-supplied input cannot assert provider-verified or confirmed terminal outcomes. |
| `decisionlock mcp-posture` | Detect bypass routes in supplied configuration files, not hidden routes elsewhere. |

Use `COMMAND --help` for each command’s exact options.

## Research status: retain the negative result

The preregistered Freeze v2 experiment did **not** validate DecisionLock’s differentiation thesis:

```text
RESEARCH_CLAIM                                = NOT_VALIDATED
DECISIONLOCK_SPECIFIC_DIFFERENTIATION_THESIS = FALSIFIED_WITHIN_PROTOCOL
```

Within that protocol, both arms recorded zero primary violations across 3,600 retained trials each, and the measured slot-hold ratio favored the no-guard baseline. This does not establish universal equivalence, system unsafety, real-provider behavior, or production conclusions. It does mean the repository provides no evidence of superior integrity outcomes over a competent baseline.

Read the [adjudication](docs/research/FREEZE_V2_RESULT_ADJUDICATION.md) before using the design as comparative evidence.

## Scope and validation

`v0.2.0rc4` is an engineering-validated release candidate, not a production-certified release. The current [green validation run](https://github.com/TensorScholar/decisionlock/actions/runs/47242790980) covers `make check`, dependency audit, and the MCP security gate on GitHub-hosted macOS with Python 3.12. It is one configuration, not a cross-platform or multi-Python matrix.

The correctness boundary is single-host, multi-process local SQLite. Only traffic routed through protected adapters is covered. A static environment secret cannot be attenuated; narrower authority requires a narrower configured secret. Provider-native token minting, upstream revocation, memory zeroization, independent penetration testing, long-duration soak testing, and controlled production-pilot evidence are not established.

See [limitations](docs/limitations.md), the [credential contract](docs/credential-contract.md), and [project status](docs/project-status.md).

## Documentation

[Architecture](docs/architecture.md) · [Product boundary](docs/product-boundary.md) · [Scenarios](docs/scenarios.md) · [Deployment](docs/production-deployment.md) · [Research record](docs/research/FREEZE_V2_RESULT_ADJUDICATION.md)

Part of the [TensorScholar](https://github.com/TensorScholar) deterministic governance stack. Licensed under [MIT](LICENSE).
