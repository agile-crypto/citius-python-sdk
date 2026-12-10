# Architecture

Snapshot: `citius-python-sdk` HEAD `3c961bc`.
Distribution `citius-python-sdk` exposes `citius_sdk`; generated dependency `citius-api-python` exposes `citius_api`.

## Layers and dependency boundaries

| Layer/path | Owns | Dependencies / evidence |
|---|---|---|
| Generated dependency | Protobuf messages/enums and gRPC stubs | Pinned Git commit in `citius-python-sdk/pyproject.toml:14` |
| Public root/services exports | Config, vocabulary, exceptions and clients | Explicit `__all__` in `citius-python-sdk/src/citius_sdk/__init__.py:56`; `citius-python-sdk/src/citius_sdk/services/__init__.py:9` |
| `config.py` | Resolved endpoint/TLS settings | Dataclasses/pathlib only (`citius-python-sdk/src/citius_sdk/config.py:5`) |
| `auth.py` | Async credential port and middleware | gRPC plus async callable/protocol (`citius-python-sdk/src/citius_sdk/auth.py:5,12`) |
| `channel.py` | File loading and async transport | Config/auth/gRPC (`citius-python-sdk/src/citius_sdk/channel.py:9,32`) |
| `errors.py` | Exception taxonomy and async mapping | gRPC and stdlib typing/functools (`citius-python-sdk/src/citius_sdk/errors.py:5,12`) |
| `vocabulary.py`, `params.py` | Intent filters and operational parameters | Generated enums/messages; no Go core import (`citius-python-sdk/src/citius_sdk/vocabulary.py:19`; `citius-python-sdk/src/citius_sdk/params.py:19`) |
| `metadata.py` | Full generated metadata view | Generated metadata and protobuf JSON (`citius-python-sdk/src/citius_sdk/metadata.py:5`) |
| `version.py` | Explicit installed-version comparison | importlib.metadata and SDK errors (`citius-python-sdk/src/citius_sdk/version.py:5,25`) |
| `services/*.py` | Builders, async dispatch, response wrappers | Shared SDK modules and the matching generated Stub (`citius-python-sdk/src/citius_sdk/services/crypto.py:23,354`) |
| `tests/` | Local transport and conversion checks | pytest/pytest-asyncio/generated bindings (`citius-python-sdk/tests/test_discovery.py:3,57`) |

The source import inventory has no server, Vault, policy-engine, provider-backend or SDK-service-to-service dependency.
There is no depguard/forbidigo/import-boundary check. Ruff's import sorting is not architectural enforcement.
Python independently mirrors core/Go vocabulary; it cannot be a Go type alias.
The declared no-business-logic boundary is in
`citius-python-sdk/IMPLEMENTATION_PLAN.md:14,18,289` and `citius-plans/GOLDEN_RULES.md:19`.

## Call and lifecycle pattern

Caller → builder/generated request → async service method → generated Stub → grpc.aio channel.
No Go-style RPCClient adapter is needed: generated Stubs accept the async channel
(`citius-python-sdk/IMPLEMENTATION_PLAN.md:32`; `citius-python-sdk/src/citius_sdk/services/crypto.py:365`).
Builders and wrappers live in the service module, not a central conversion layer.
The SDK creates transport messages, not core domain entities.

Every client follows the same structure:

- Constructor accepts a borrowed channel, timeout and `close_channel=False`.
- `connect(config, token_provider=...)` creates and owns a channel.
- Methods await the Stub, apply `_deadline`, map transport failures and return a wrapper or catalogue message.
- `close` and async context manager close only owned channels.

Evidence: `citius-python-sdk/src/citius_sdk/services/crypto.py:357,370,383,390,427`.
The synchronous `connect` factory creates an asynchronous client; it is not a synchronous RPC API.
All 23 RPC methods are async. No sync client, embedded module or automatic retry controller exists.

## Domain concepts and design patterns

| Concern | Current convention | Evidence |
|---|---|---|
| Intent, not algorithm choice | Scope plus security/primitive/provider filters builds a scope-spec oneof | `citius-python-sdk/src/citius_sdk/vocabulary.py:48,359`; `citius-python-sdk/src/citius_sdk/services/key_management.py:55` |
| Immutable configuration | Frozen/slotted dataclasses validate endpoint, paired TLS fields and positive limits | `citius-python-sdk/src/citius_sdk/config.py:9,25,40,50` |
| Operational parameters | Separate dataclasses and union-arm helpers for encryption/signature context | `citius-python-sdk/src/citius_sdk/params.py:96,141,153,194` |
| Presence-aware response view | Preserve full proto; optional metadata/messages use HasField | `citius-python-sdk/src/citius_sdk/services/crypto.py:284`; `citius-python-sdk/src/citius_sdk/services/key_management.py:408,538` |
| Catalogue data | Discovery/provider return generated messages rather than copied domain views | `citius-python-sdk/src/citius_sdk/services/discovery.py:25,69`; `citius-python-sdk/src/citius_sdk/services/provider.py:36` |
| Credential port | TokenProvider protocol, static and async callable providers | `citius-python-sdk/src/citius_sdk/auth.py:12,21,31` |
| Middleware | Four interceptors share authorization replacement; timeout and metadata are forwarded | `citius-python-sdk/src/citius_sdk/auth.py:40,59,75,91,107` |
| Error normalization | Status → typed exception; no domain operation chain or rich gRPC detail parser | `citius-python-sdk/src/citius_sdk/errors.py:60,73,84` |

## Boundary-pattern comparison

| Boundary pattern | SDK equivalent / deliberate absence | Evidence |
|---|---|---|
| Consumer-defined interface / DI | Async TokenProvider, injected channel/stub; no repositories | `citius-python-sdk/src/citius_sdk/auth.py:12`; `citius-python-sdk/src/citius_sdk/services/crypto.py:357` |
| Functional options | Keyword-only arguments and dataclasses, not closure options | `citius-python-sdk/src/citius_sdk/services/key_management.py:55`; `citius-python-sdk/src/citius_sdk/config.py:41` |
| Structured errors with operation | Typed Python exceptions with status/message; no Op/cause taxonomy port | `citius-python-sdk/src/citius_sdk/errors.py:12,60,92` |
| Proto-domain wrapper | Generated response/metadata views; not storage-proto embedding | `citius-python-sdk/src/citius_sdk/metadata.py:9`; `citius-python-sdk/src/citius_sdk/services/key_management.py:233` |
| Per-request factories | Token acquisition is per RPC; clients/channels are long-lived and not reconstructed per request | `citius-python-sdk/src/citius_sdk/auth.py:44`; `citius-python-sdk/src/citius_sdk/services/crypto.py:370` |
| Repository/KMS/DB retry/oplog | Outside SDK; no storage or policy implementation | `citius-python-sdk/IMPLEMENTATION_PLAN.md:284,289` |
| Event classification/audit sink | Only forwarded user context and metadata rendering; no eventer/redaction pipeline | `citius-python-sdk/src/citius_sdk/metadata.py:31,35`; `api/proto/messages/metadata.proto:343` |

Comparison sources:
`citius-server/Boundary-Patterns/Boundary (HashiCorp)/Overview design patterns.md:5,8,10,18`
and `citius-server/Boundary-Patterns/CaaS Implementation Plan — Boundary-Inspired Architecture.md:78,122,153,197`.
Do not import server-specific handlers, factories or KMS patterns into a remote client without a real requirement.

## Go and deployment comparison

Both SDKs own transport, credential attachment, request ergonomics and metadata.
Go has seven clients, a per-service RPCClient seam, YAML resolution and an optional direct-handler embedded module.
Python has five grpc.aio clients, no YAML merge/file-token provider and no embedded/sync layer.
The topology's single generated ownership remains applicable; Python maintains its own vocabulary with parity tests
(`citius-server/docs/CODE_SHARING_MODULE_TOPOLOGY.md:137,194`; `citius-python-sdk/tests/test_vocabulary.py:27,57`).
Deployment product modes are not Python features by documentation alone.
`citius-server/docs/DEPLOYMENT_MODES_DESIGN.md:3` is superseded.
Keep Python thin and remote; local fake gRPC tests do not establish an embedded-domain deployment.