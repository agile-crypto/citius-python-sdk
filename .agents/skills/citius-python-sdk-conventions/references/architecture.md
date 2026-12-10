# Architecture

Distribution `citius-python-sdk` exposes `citius_sdk`; generated dependency `citius-api-python` exposes `citius_api`.

## Layers and dependency boundaries

| Layer/path | Owns | Dependencies / evidence |
|---|---|---|
| Generated dependency | Protobuf messages/enums and gRPC stubs | Pinned Git commit in `citius-python-sdk/pyproject.toml` (`project`) |
| Public root/services exports | Config, vocabulary, exceptions and clients | Explicit `__all__` in `citius-python-sdk/src/citius_sdk/__init__.py`; `citius-python-sdk/src/citius_sdk/services/__init__.py` |
| `config.py` | Resolved endpoint/TLS settings | Dataclasses/pathlib only (`citius-python-sdk/src/citius_sdk/config.py`) |
| `auth.py` | Async credential port and middleware | gRPC plus async callable/protocol (`citius-python-sdk/src/citius_sdk/auth.py` (`TokenProvider`)) |
| `channel.py` | File loading and async transport | Config/auth/gRPC (`citius-python-sdk/src/citius_sdk/channel.py` (`create_channel`)) |
| `errors.py` | Exception taxonomy and async mapping | gRPC and stdlib typing/functools (`citius-python-sdk/src/citius_sdk/errors.py` (`CitiusError`)) |
| `vocabulary.py`, `params.py` | Intent filters and operational parameters | Generated enums/messages; no Go core import (`citius-python-sdk/src/citius_sdk/vocabulary.py`; `citius-python-sdk/src/citius_sdk/params.py`) |
| `metadata.py` | Full generated metadata view | Generated metadata and protobuf JSON (`citius-python-sdk/src/citius_sdk/metadata.py`) |
| `version.py` | Explicit installed-version comparison | importlib.metadata and SDK errors (`citius-python-sdk/src/citius_sdk/version.py` (`check_api_compatibility`)) |
| `services/*.py` | Builders, async dispatch, response wrappers | Shared SDK modules and the matching generated Stub (`citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient`)) |
| `tests/` | Local transport and conversion checks | pytest/pytest-asyncio/generated bindings (`citius-python-sdk/tests/test_discovery.py` (`discovery_server`)) |

The source import inventory has no server, Vault, policy-engine, provider-backend or SDK-service-to-service dependency.
There is no depguard/forbidigo/import-boundary check. Ruff's import sorting is not architectural enforcement.
Python independently mirrors core/Go vocabulary; it cannot be a Go type alias.
The declared no-business-logic boundary is in
`citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 1. Objective; § 9. Out of scope); `citius-plans/GOLDEN_RULES.md`.

## Call and lifecycle pattern

Caller → builder/generated request → async service method → generated Stub → grpc.aio channel.
No separate RPC adapter layer is needed: generated Stubs accept the async channel
(`citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 2. Design principles carried from `citius-go-sdk`); `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.__init__`)).
Builders and wrappers live in the service module, not a central conversion layer.
The SDK creates transport messages, not core domain entities.

Every client follows the same structure:

- Constructor accepts a borrowed channel, timeout and `close_channel=False`.
- `connect(config, token_provider=...)` creates and owns a channel.
- Methods await the Stub, apply `_deadline`, map transport failures and return a wrapper or catalogue message.
- `close` and async context manager close only owned channels.

Evidence: `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.__init__`, `CryptoClient.connect`, `CryptoClient._deadline`, `CryptoClient.encrypt`, `CryptoClient.close`).
The synchronous `connect` factory creates an asynchronous client; it is not a synchronous RPC API.
All RPC methods are async. No sync client, embedded module or automatic retry controller exists.

## Domain concepts and design patterns

| Concern | Current convention | Evidence |
|---|---|---|
| Intent, not algorithm choice | Scope plus security/primitive/provider filters builds a scope-spec oneof | `citius-python-sdk/src/citius_sdk/vocabulary.py` (`Primitive`, `build_scope_spec`); `citius-python-sdk/src/citius_sdk/services/key_management.py` (`create_key_request`) |
| Immutable configuration | Frozen/slotted dataclasses validate endpoint, paired TLS fields and positive limits | `citius-python-sdk/src/citius_sdk/config.py` (`TLSConfig.__post_init__`, `TLSConfig`, `ClientConfig.__post_init__`) |
| Operational parameters | Separate dataclasses and union-arm helpers for encryption/signature context | `citius-python-sdk/src/citius_sdk/params.py` (`AeadParams`, `VendorEncryptionParams`, `encryption_params_arm`, `signature_context_arm`) |
| Presence-aware response view | Preserve full proto; optional metadata/messages use HasField | `citius-python-sdk/src/citius_sdk/services/crypto.py` (`EncryptResult.metadata`); `citius-python-sdk/src/citius_sdk/services/key_management.py` (`MigrateKeyResult.key_bytes_preserved`, `ValidateKeyOperationResult.current_extractable`) |
| Catalogue data | Discovery/provider return generated messages rather than copied domain views | `citius-python-sdk/src/citius_sdk/services/discovery.py` (`DiscoveryClient`, `DiscoveryClient.list_templates`); `citius-python-sdk/src/citius_sdk/services/provider.py` (`ProviderClient`) |
| Credential port | TokenProvider protocol, static and async callable providers | `citius-python-sdk/src/citius_sdk/auth.py` (`TokenProvider`, `StaticTokenProvider`, `CallableTokenProvider`) |
| Middleware | Four interceptors share authorization replacement; timeout and metadata are forwarded | `citius-python-sdk/src/citius_sdk/auth.py` (`_with_bearer_metadata`, `BearerAuthInterceptor`, `UnaryStreamBearerInterceptor`, `StreamUnaryBearerInterceptor`, `StreamStreamBearerInterceptor`) |
| Error normalization | Status → typed exception; no domain operation chain or rich gRPC detail parser | `citius-python-sdk/src/citius_sdk/errors.py` (`AlreadyExistsError`, `from_rpc_error`, `map_rpc_errors`) |

## Boundary-pattern comparison

| Boundary pattern | SDK equivalent / deliberate absence | Evidence |
|---|---|---|
| Consumer-defined interface / DI | Async TokenProvider, injected channel/stub; no repositories | `citius-python-sdk/src/citius_sdk/auth.py` (`TokenProvider`); `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.__init__`) |
| Functional options | Keyword-only arguments and dataclasses, not closure options | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`create_key_request`); `citius-python-sdk/src/citius_sdk/config.py` (`ClientConfig`) |
| Structured errors with operation | Typed Python exceptions with status/message; no Op/cause taxonomy port | `citius-python-sdk/src/citius_sdk/errors.py` (`CitiusError`, `AlreadyExistsError`, `map_rpc_errors.wrapper`) |
| Proto-domain wrapper | Generated response/metadata views; not storage-proto embedding | `citius-python-sdk/src/citius_sdk/metadata.py` (`OperationMetadata`); `citius-python-sdk/src/citius_sdk/services/key_management.py` (`KeyMetadataView`) |
| Per-request factories | Token acquisition is per RPC; clients/channels are long-lived and not reconstructed per request | `citius-python-sdk/src/citius_sdk/auth.py` (`_with_bearer_metadata`); `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.connect`) |
| Repository/KMS/DB retry/oplog | Outside SDK; no storage or policy implementation | `citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 9. Out of scope) |
| Event classification/audit sink | Only forwarded user context and metadata rendering; no eventer/redaction pipeline | `citius-python-sdk/src/citius_sdk/metadata.py` (`OperationMetadata.user_context`, `OperationMetadata.to_dict`); `api/proto/messages/metadata.proto` (`OperationMetadata`) |

Do not import server-specific handlers, factories or KMS patterns into a remote client without a real requirement.

## Go and deployment comparison

Both SDKs own transport, credential attachment, request ergonomics and metadata.
Go has seven clients that take a `grpc.ClientConnInterface` and YAML configuration
(`citius-go-sdk/client/streamingcrypto/client.go` (`NewClient`, `NewClientFromConfig`); `citius-go-sdk/client/config/config.go`).
Python has five grpc.aio clients, no YAML merge/file-token provider and no embedded/sync layer.
Generated bindings have a single upstream owner; Python maintains its own vocabulary with parity tests
(`citius-python-sdk/tests/test_vocabulary.py` (`test_every_scope_has_a_mapping`, `test_scope_maps_to_arm_and_value`)).
Deployment product modes are not Python features by documentation alone.
Keep Python thin and remote; local fake gRPC tests do not establish an embedded-domain deployment.