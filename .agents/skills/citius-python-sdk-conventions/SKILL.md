---
name: citius-python-sdk-conventions
description: "Use before changing, reviewing or planning the async Citius Python SDK: generated gRPC wrappers, intent vocabulary, exceptions, TLS and per-call credentials, deadlines, typing, pytest and CI checks."
---

# Citius Python SDK conventions

## Scope

This is distribution `citius-python-sdk`, import package `citius_sdk`.
It is an async-only remote gRPC SDK, not an algorithm implementation or embedded core.
Five clients wrap a subset of the current API's RPCs.
Generated messages/stubs are supplied by `citius-api-python`, imported as `citius_api`.

## Layout

| Path | Owns | May depend on |
|---|---|---|
| `src/citius_sdk/__init__.py` | Explicit public vocabulary/error/config exports | SDK modules |
| `config.py` | Immutable endpoint, TLS, deadline and size settings | Dataclasses, pathlib |
| `auth.py` | Async token protocol and four bearer interceptors | asyncio-compatible callables, gRPC |
| `channel.py` | Async channel/TLS-file construction | Config, auth, pathlib, gRPC |
| `errors.py` | Status-code exception mapping and decorator | gRPC, typing, functools |
| `vocabulary.py` | Scope/security/provider intent vocabulary | Generated enum/messages; no server/core imports |
| `params.py` | Operation-parameter and signature-context dataclasses | Generated parameter messages |
| `metadata.py` | Lossless operation metadata view/rendering | Generated metadata, protobuf JSON |
| `version.py` | Explicit API distribution compatibility check | importlib.metadata, SDK errors |
| `services/` | Async RPC methods, builders and response views | Shared SDK modules and generated stubs |
| `tests/` | Builder/config tests and local fake gRPC servers | SDK, pytest, pytest-asyncio, generated bindings |
| `pyproject.toml`, `.github/workflows/ci.yml` | Packaging, Ruff, pytest and CI | Published/pinned dependency declarations |

## Before you change code

1. Read the workspace golden rules and this skill's reference files.
2. Record existing edits and the generated API pin. Do not vendor or regenerate bindings here.
3. Query the graph, then verify the actual source; `.proto` is not graph-indexed.
4. Identify the public export, service method, builder, response and tests affected.
5. Compare both the installed pinned bindings and current `api/proto`.
   Package-version equality does not prove current schema or Go SDK parity.
6. Preserve the async channel/await/deadline/close pattern and per-RPC identity.
7. Separate local structural validation from server-owned policy and provider decisions.
8. Inspect oneof presence and complete metadata, not only truthy/default property values.

## Most important rules

- **R1.4** — Domain policy, lifecycle and crypto orchestration stay in core/server.
- **PY-SDK-1 / R1.10** — Bindings remain upstream; keep the dependency pin and recorded version aligned.
- **PY-SDK-2** — Await RPCs; distinguish owned from borrowed channels and close only owned channels.
- **PY-SDK-3** — Validate builders locally and respect explicit proto oneofs; do not simulate server behavior.
- **PY-SDK-4** — Preserve full response/metadata protos and report absent optional messages as absent.
- **PY-SDK-5 / R2.3** — Normalize AioRpcError by status into exceptions; assert types/codes, not strings.
- **PY-SDK-6** — Default to TLS; pair mTLS files; hostname overrides and insecure mode are development-only.
- **PY-SDK-7** — Fetch tokens per call; replace authorization metadata without discarding unrelated metadata.
- **R5.5** — Do not log tokens, key/PIN bytes or credential objects; user context is non-secret.
- **PY-SDK-8** — Match annotations to real generated types; mypy and PEP 561 completeness are not enforced today.
- **PY-SDK-9** — Test real async stub wiring against local fake servers with deterministic cleanup.
- **PY-SDK-10** — Run the actual pip/Ruff/pytest/build CI sequence.
- **PY-SDK-11** — Keep the Ruff profile and `requires-python` floor in `pyproject.toml`; format is a separate check.
- **PY-SDK-12** — Do not add blind retries for state-changing RPCs; no SDK retry policy exists.
- **R4.4 / R4.5 / R4.6** — Use negative controls, preserve assertions and require independent crypto evidence.

## Before you commit

From the repository root, mirror `.github/workflows/ci.yml`:

- `python -m pip install --disable-pip-version-check ".[test]"`
- `ruff check .`
- `pytest`
- `python -m build`

CI runs the Python matrix in `strategy.matrix.python-version`, on PRs and pushes to main.
Use a development environment with the test extra installed.

README also documents `uv run ruff format --check src tests` and `uv run ruff check src tests`.
Formatting passed locally but is not run by CI.
Mypy is not configured, installed by the test extra, or run by CI.
There is no Makefile or repository pre-commit/pre-push gate; R6.6 means run the commands above.
Record check failures and unsupported environments instead of claiming a green full matrix.

## References

- [Hard rules](./RULES.md)
- [Architecture and Boundary pattern mapping](./references/architecture.md)
- [Full rule catalogue and evidence](./references/rules.md)
- [Public surfaces, Go parity and generated compatibility](./references/contracts.md)
- [CI, local commands, linters and measured baseline](./references/checks.md)
- [TLS, credentials, audit and supply chain](./references/security.md)
- [Findings and doc/code disagreements](./references/findings.md)

