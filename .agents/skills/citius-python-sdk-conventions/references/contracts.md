# Public contracts and compatibility

## Package and generated dependency

Distribution: `citius-python-sdk`, version `0.1.0.dev0`, Python >=3.10
(`citius-python-sdk/pyproject.toml:6,7,12`).
Imports: `citius_sdk`, with clients under `citius_sdk.services`.
The root __all__ exports configuration, token providers, errors, metadata, intent/parameter vocabulary and version helpers;
service __all__ exports the five clients
(`citius-python-sdk/src/citius_sdk/__init__.py:56`; `citius-python-sdk/src/citius_sdk/services/__init__.py:9`).
Builders/result classes are public symbols in their service modules, not all root re-exports.

`citius-api-python` is pinned to Git commit `9297df08d36d3810fc4cdc8bd7a4695b5f856827`.
gRPC is constrained to >=1.84,<2 (`citius-python-sdk/pyproject.toml:14,15`).
The recorded compatible API distribution is `0.0.0.dev0+717efdb1cfbc`
(`citius-python-sdk/src/citius_sdk/version.py:12`).
The installed scratch dependency matches this version and the version tests pass.
`check_api_compatibility()` is an explicit helper, not called automatically by client connect.
It checks distribution-version equality only, not commit/provenance, service behavior or wire schema.

Generated modules are imported from `citius_api.messages`, `.types` and `.services`.
Current upstream generation produces protobuf Python/pyi v36.1 and gRPC Python v1.84.0
(`api/proto/buf.gen.python.yaml:4,7,10`).
Upstream packaging namespaces imports and ships `citius_api/py.typed` and pyi files
(`api/scripts/package_python_bindings.py:31,123,157`).
The installed dependency has 28 pyi files and its own marker; the SDK does not ship one.
Never regenerate/vendor these bindings inside the SDK.

## Async-only service surface and Go parity

| Client | Implemented Python RPC methods | Go/API scope not wrapped in Python | Evidence |
|---|---|---|---|
| CryptoClient | encrypt, decrypt, sign, verify, digest_sign, digest_verify (6) | GenerateMAC, VerifyMAC, Digest, Xof, GenerateRandom, SeedRandom | `citius-python-sdk/src/citius_sdk/services/crypto.py:390`; `api/proto/services/crypto_service.proto:81,88,97,109,118,125` |
| KeyManagementClient | create_key, read_key, list_keys, transform_key, migrate_key, validate_key_operation (6) | DeleteKey, RotateKey, UpdateKeyPolicy, UpdateKeyState, ExportKey, ImportKey | `citius-python-sdk/src/citius_sdk/services/key_management.py:582`; `api/proto/services/key_management_service.proto:56,64,85,94,134,141` |
| CryptoPolicyClient | create_policy, read_policy, update_policy (3) | DeleteCryptoPolicy, ListCryptoPolicies, EvaluatePolicy, BatchEvaluatePolicy | `citius-python-sdk/src/citius_sdk/services/crypto_policy.py:190`; `api/proto/services/crypto_policy_service.proto:43,56,70,79` |
| DiscoveryClient | list_templates, get_template, list_scopes (3) | Covers the three discovery RPCs | `citius-python-sdk/src/citius_sdk/services/discovery.py:62,74,84` |
| ProviderClient | list_providers, get_provider, list_provider_instances, get_provider_instance, match_providers (5) | Register/Update/DeleteProviderInstance | `citius-python-sdk/src/citius_sdk/services/provider.py:73,90,99,116,127`; `citius-go-sdk/client/provider/client.go:47,59,63` |
| No key-establishment client | None | All six RPCs | `citius-python-sdk/src/citius_sdk/services/__init__.py:9`; `citius-go-sdk/client/keyestablishment/client.go:40` |
| No streaming-crypto client | None | All 50 stateful unary RPCs | `citius-python-sdk/src/citius_sdk/services/__init__.py:9`; `citius-go-sdk/client/streamingcrypto/rpc_client.go:20` |

Totals verified from source: Python 23 methods, current api/proto 98 RPCs across seven services.
Go's typed KeyManagementClient itself lacks UpdateKeyState although its RPCClient includes it.
Neither SDK should be described as perfectly proto-complete.
Python has interceptors for all four gRPC cardinalities, but that does not add a streaming service client.
No synchronous clients, YAML service resolution, token-file provider or in-process embedded implementation exists.

## Builders and intent vocabulary

| Surface | Contract / caveat | Evidence |
|---|---|---|
| `create_key_request` | Name plus scope or template_id; security/primitive filters require scope; optional policy/provider selection | `citius-python-sdk/src/citius_sdk/services/key_management.py:55,78` |
| `read_key_request` | Optional version; positive/allowed versions remain server validation | `citius-python-sdk/src/citius_sdk/services/key_management.py:115` |
| `list_keys_request` | Provider/policy/lifecycle/page controls; no ergonomic scope-spec filter, unlike Go | `citius-python-sdk/src/citius_sdk/services/key_management.py:126`; `citius-go-sdk/client/keymanagement/requests.go:187` |
| `transform_key_request` | Name, retain_key_bytes and template_id; no scope/filter parameters, unlike Go | `citius-python-sdk/src/citius_sdk/services/key_management.py:153`; `citius-go-sdk/client/keymanagement/requests.go:318` |
| Migration builders | Exactly one provider type or instance; mutate requires non-unspecified strategy; validation can assess all strategies | `citius-python-sdk/src/citius_sdk/services/key_management.py:168,201` |
| Crypto builders | Key/data/metadata checks; EncryptionParams and SignatureContext select oneof arms | `citius-python-sdk/src/citius_sdk/services/crypto.py:59,90,121,197`; `citius-python-sdk/src/citius_sdk/params.py:153,194` |
| Policy builders | Name/document/format; optional expected_version on update | `citius-python-sdk/src/citius_sdk/services/crypto_policy.py:35,57` |
| Discovery/provider methods | Build requests internally or accept a raw request; catalogue responses are generated messages | `citius-python-sdk/src/citius_sdk/services/discovery.py:62`; `citius-python-sdk/src/citius_sdk/services/provider.py:73` |

Vocabulary defines 30 scopes/12 primitives, including two asymmetric-encryption scopes absent from current Go/core mapping
(`citius-python-sdk/src/citius_sdk/vocabulary.py:129,142`; `citius-go-sdk/client/common/scope/scope.go:14`).
`SecurityProperties` and primitive properties preserve unset optional booleans.
`ProviderRequirements` instead initializes and sends all bools as explicit false
(`citius-python-sdk/src/citius_sdk/vocabulary.py:246,277,289`).
This is not equivalent to proto field absence, even though current core uses true as a hard requirement and false as none
(`api/proto/types/implementation.proto:190,208`; `citius-core/provider_requirements.go:17`).
Python adds memory_safe compared with the Go SDK's local requirements helper.

Public service methods accept raw generated requests. Builder validation is not automatically re-run on those requests.
Do not promise exhaustive local proto validation; the connected server owns policy and full semantic checks.
Do not equate a fake server's accepted request with a real provider's accepted intent.

## Responses, metadata and errors

Crypto/key/policy result objects retain `.proto`; catalogue calls return generated messages.
Metadata retains full provider output and uses protobuf JSON rendering with field names/defaults
(`citius-python-sdk/src/citius_sdk/metadata.py:16,35`).
Bytes render as protobuf JSON/base64, not raw-byte JSON. Field absence/unknown fields still require the original proto for wire round-tripping.
`.proto` is mutable; a view advertised as read-only is not a frozen message.
Optional messages use HasField and meaningful missing migration/current-state booleans return None
(`citius-python-sdk/src/citius_sdk/services/key_management.py:408,538`).

The exception map covers UNAUTHENTICATED, PERMISSION_DENIED, NOT_FOUND, INVALID_ARGUMENT,
FAILED_PRECONDITION, UNIMPLEMENTED, DEADLINE_EXCEEDED, UNAVAILABLE and ALREADY_EXISTS.
Other codes fall back to CitiusError (`citius-python-sdk/src/citius_sdk/errors.py:60`).
Each exception carries `code` and `message`; mapped errors retain the original AioRpcError as cause.
There is no Op field or grpcio-status/trailer-detail extraction.
Config/path errors are normal ValueError/FileNotFoundError; they are not remote status exceptions.
`from_rpc_error` forwards server details unchanged and is not a secret sanitizer (`:77`).

## Current API drift, not just package-version drift

- Default Encrypt/Decrypt builders omit the required scope_params arm; sign/verify explicitly set no_context (`citius-python-sdk/src/citius_sdk/services/crypto.py:77,108,126,127`; `api/proto/messages/encryption.proto:25,55`).
- DigestSign permits omitted hash 0 and OTHER 200; current proto forbids both, removes OID, and DigestVerify uses metadata.digest_hash (`citius-python-sdk/src/citius_sdk/services/crypto.py:202,224`; `api/proto/messages/signing.proto:88,92,115`).
- The installed pinned metadata descriptor lacks digest_hash. Keeping its proto preserves its snapshot, not a newer named-field API (`citius-python-sdk/src/citius_sdk/version.py:12`; `api/proto/messages/metadata.proto:354`).
- Builders expose provider_configuration, which current CreateKey/import proto reserves (`citius-python-sdk/src/citius_sdk/services/key_management.py:66,110`; `api/proto/messages/key_management.proto:100,363`).
- Views expose extractable while current proto reserves it and reports exportability/generated_in_provider (`citius-python-sdk/src/citius_sdk/services/key_management.py:269,538`; `api/proto/messages/key_management.proto:168,194,799`).

Upstream metadata describes additive minor versus breaking major version changes
(`api/proto/messages/metadata.proto:333,334`).
Check field numbers/oneofs/reservations and artifacts before changing the pin.
Version tests do not establish current Go/Python parity or live-server compatibility.