# Citius Python SDK hard rules

Evidence and limitations: `.agents/skills/citius-python-sdk-conventions/references/`.
`CI` means the configured workflow; a local run on one interpreter is not the CI matrix.

| ID | Rule | Enforced |
|---|---|---|
| R1.4 | Keep policy/lifecycle/provider orchestration and cryptography in core/server, not Python clients. | review |
| R1.10 | Never vendor/edit generated bindings here or stage generated output/graphify-out. | review |
| PY-SDK-1 | Keep the citius-api-python pin and recorded compatible distribution version aligned; schema changes belong upstream. | test/CI (version only); review |
| PY-SDK-2 | Use grpc.aio and await calls with positive deadlines; close owned channels, not borrowed channels. | test/CI (partial); review |
| PY-SDK-3 | Builders reject structural failures before RPCs; set required oneofs explicitly and preserve intentional absence. Do not fabricate server results. | test/CI (partial); review |
| PY-SDK-4 | Preserve complete generated responses/OperationMetadata and use HasField for optional messages; replay output with its original metadata. | test/CI (partial); review |
| PY-SDK-5 | Decorate async service RPCs with map_rpc_errors; map AioRpcError by status, with CitiusError fallback. Local config/file errors remain local exceptions. | test/CI (partial); review |
| PY-SDK-6 | Keep TLS enabled for real deployments, pair client cert/key, and reject TLS options when disabled. Hostname override is local/test-only. | test/CI (configuration only); review |
| PY-SDK-7 | Acquire tokens per RPC, replace authorization case-insensitively and preserve other call metadata/options. Never fix a multi-user identity globally. | test/CI (unary only); review |
| PY-SDK-8 | Match annotations to real generated/runtime types. Do not claim mypy or published PEP 561 completeness without a configured check and shipped marker. | review |
| PY-SDK-9 | Use pytest/pytest-asyncio, local fake gRPC servers, ephemeral ports and finally/async-context cleanup; assert contract behavior, not mock trivia. | test/CI (partial); review |
| PY-SDK-10 | Mirror CI: install .[test], ruff check ., pytest, python -m build; record environment and blocked checks. | CI; review |
| PY-SDK-11 | Preserve the Ruff profile (`tool.ruff`, `tool.ruff.lint`) and the `requires-python` floor in `pyproject.toml`; formatting is separately documented, not in CI. | lint (`pyproject.toml`)/CI; review |
| PY-SDK-12 | Do not add mutation retries without an idempotency contract; no SDK-level retry policy is configured today. | review |
| R2.3 | Assert normalized exception types/status codes, not message strings, for RPC failures. | review |
| R3.2 | Reject unsupported input/options rather than silently discarding them or promising unsupported parity. | review |
| R4.4 | Prove added checks with negative controls and restore the original bytes. | review |
| R4.5 | Do not weaken existing expectations to pass or edit conformance cases as an agent. | review |
| R4.6 | Crypto changes need official vectors or independent interop, not fake/self round-trips alone. | review |
| R5.5 | Never log key/PIN/token bytes or credential objects. Use deployment secret references and non-secret user context. | review |
| R6.1 | Comments explain intent; omit plan/ticket/process IDs and staged-work notes from code. | review |
| R6.6 | Keep commits scoped, run this repo's CI commands, stage explicit paths, never bypass verification/amend, and push only when asked. | review |