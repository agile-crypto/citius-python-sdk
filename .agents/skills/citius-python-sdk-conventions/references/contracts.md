# Public contracts and compatibility

## Package and generated dependency

Distribution `citius-python-sdk`; version and minimum Python are declared in
`citius-python-sdk/pyproject.toml` (`project`).
Imports: `citius_sdk`, with clients under `citius_sdk.services`.
The root __all__ exports configuration, token providers, errors, metadata, intent/parameter vocabulary and version helpers;
service __all__ exports the five clients
(`citius-python-sdk/src/citius_sdk/__init__.py`; `citius-python-sdk/src/citius_sdk/services/__init__.py`).
Builders/result classes are public symbols in their service modules, not all root re-exports.

`citius-api-python` is pinned to a full Git commit and gRPC to a version range (`citius-python-sdk/pyproject.toml` (`project`)).
The recorded compatible API distribution version is
`citius-python-sdk/src/citius_sdk/version.py` (`_COMPATIBLE_API_VERSION`).
`citius-python-sdk/tests/test_version.py` (`test_installed_matches_recorded_pin`) checks that the installed dependency matches it.
`check_api_compatibility()` is an explicit helper, not called automatically by client connect.
It checks distribution-version equality only, not commit/provenance, service behavior or wire schema.

Generated modules are imported from `citius_api.messages`, `.types` and `.services`.
Upstream generation pins its protobuf and gRPC plugin versions in
`api/proto/buf.gen.python.yaml` (`plugins`).
Upstream packaging namespaces imports and ships `citius_api/py.typed` and pyi files
(`api/scripts/package_python_bindings.py` (`rewrite_imports`, `assemble`)).
The generated dependency has its own marker; the SDK does not ship one.
Never regenerate/vendor these bindings inside the SDK.

## Async-only service surface and Go parity

| Client | Implemented Python RPC methods | Go/API scope not wrapped in Python | Evidence |
|---|---|---|---|
| CryptoClient | encrypt, decrypt, sign, verify, digest_sign, digest_verify | GenerateMAC, VerifyMAC, Digest, Xof, GenerateRandom, SeedRandom | `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.encrypt`); `api/proto/services/crypto_service.proto` (`GenerateMAC`, `VerifyMAC`, `Digest`, `Xof`, `GenerateRandom`, `SeedRandom`) |
| KeyManagementClient | create_key, read_key, list_keys, transform_key, migrate_key, validate_key_operation | DeleteKey, RotateKey, UpdateKeyPolicy, UpdateKeyState, ExportKey, ImportKey | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`KeyManagementClient.create_key`); `api/proto/services/key_management_service.proto` (`DeleteKey`, `RotateKey`, `UpdateKeyState`, `UpdateKeyPolicy`, `ExportKey`, `ImportKey`) |
| CryptoPolicyClient | create_policy, read_policy, update_policy | DeleteCryptoPolicy, ListCryptoPolicies, EvaluatePolicy, BatchEvaluatePolicy | `citius-python-sdk/src/citius_sdk/services/crypto_policy.py` (`CryptoPolicyClient.create_policy`); `api/proto/services/crypto_policy_service.proto` (`DeleteCryptoPolicy`, `ListCryptoPolicies`, `EvaluatePolicy`, `BatchEvaluatePolicy`) |
| DiscoveryClient | list_templates, get_template, list_scopes | Covers the three discovery RPCs | `citius-python-sdk/src/citius_sdk/services/discovery.py` (`DiscoveryClient.list_templates`, `DiscoveryClient.get_template`, `DiscoveryClient.list_scopes`) |
| ProviderClient | list_providers, get_provider, list_provider_instances, get_provider_instance, match_providers | Register/Update/DeleteProviderInstance | `citius-python-sdk/src/citius_sdk/services/provider.py` (`ProviderClient.list_providers`, `ProviderClient.get_provider`, `ProviderClient.list_provider_instances`, `ProviderClient.get_provider_instance`, `ProviderClient.match_providers`); `citius-go-sdk/client/provider/client.go` (`Client.GetProviderInstance`, `Client.MatchProviders`) |
| No key-establishment client | None | All key-establishment RPCs | `citius-python-sdk/src/citius_sdk/services/__init__.py`; `citius-go-sdk/client/keyestablishment/client.go` (`Client.DeriveKey`); `api/proto/services/key_establishment_service.proto` |
| No streaming-crypto client | None | All stateful streaming-crypto RPCs | `citius-python-sdk/src/citius_sdk/services/__init__.py`; `citius-go-sdk/client/streamingcrypto/client.go` (`Client`); `api/proto/services/streaming_crypto_service.proto` |

Count RPCs from `api/proto/services/*.proto` when you need a number; do not copy one from here.
Go's KeyManagement client also lacks UpdateKeyState (`citius-go-sdk/client/keymanagement/client.go` (`Client`)).
Neither SDK should be described as perfectly proto-complete.
Python has interceptors for all four gRPC cardinalities, but that does not add a streaming service client.
No synchronous clients, YAML service resolution, token-file provider or in-process embedded implementation exists.

## Builders and intent vocabulary

| Surface | Contract / caveat | Evidence |
|---|---|---|
| `create_key_request` | Name plus scope or template_id; security/primitive filters require scope; optional policy/provider selection | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`create_key_request`) |
| `read_key_request` | Optional version; positive/allowed versions remain server validation | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`read_key_request`) |
| `list_keys_request` | Provider/policy/lifecycle/page controls; no ergonomic scope-spec filter, unlike Go | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`list_keys_request`); `citius-go-sdk/client/keymanagement/requests.go` (`ListKeysRequest.WithScope`) |
| `transform_key_request` | Name, retain_key_bytes and template_id; no scope/filter parameters, unlike Go | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`transform_key_request`); `citius-go-sdk/client/keymanagement/requests.go` (`NewTransformKeyRequest`) |
| Migration builders | Exactly one provider type or instance; mutate requires non-unspecified strategy; validation can assess all strategies | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`migrate_key_request`, `validate_migration_request`) |
| Crypto builders | Key/data/metadata checks; EncryptionParams and SignatureContext select oneof arms | `citius-python-sdk/src/citius_sdk/services/crypto.py` (`encrypt_request`, `decrypt_request`, `_set_signature_context`, `digest_sign_request`); `citius-python-sdk/src/citius_sdk/params.py` (`encryption_params_arm`, `signature_context_arm`) |
| Policy builders | Name/document/format; optional expected_version on update | `citius-python-sdk/src/citius_sdk/services/crypto_policy.py` (`create_policy_request`, `update_policy_request`) |
| Discovery/provider methods | Build requests internally or accept a raw request; catalogue responses are generated messages | `citius-python-sdk/src/citius_sdk/services/discovery.py` (`DiscoveryClient.list_templates`); `citius-python-sdk/src/citius_sdk/services/provider.py` (`ProviderClient.list_providers`) |

Vocabulary includes asymmetric-encryption scopes absent from the current Go SDK mapping
(`citius-python-sdk/src/citius_sdk/vocabulary.py` (`Scope`, `_SCOPE_TABLE`); `citius-go-sdk/client/common/scope/scope.go`).
`SecurityProperties` and primitive properties preserve unset optional booleans.
`ProviderRequirements` instead initializes and sends all bools as explicit false
(`citius-python-sdk/src/citius_sdk/vocabulary.py` (`SecurityProperties`, `ProviderRequirements`, `ProviderRequirements.to_proto`)).
This is not equivalent to proto field absence, even though current core uses true as a hard requirement and false as none
(`api/proto/types/implementation.proto` (`ProviderRequirements.fips_140_certified`); `citius-core/provider_requirements.go` (`ProviderRequirements`, `ProviderRequirementsFromProto`)).
Python adds memory_safe compared with the Go SDK's local requirements helper.

Public service methods accept raw generated requests. Builder validation is not automatically re-run on those requests.
Do not promise exhaustive local proto validation; the connected server owns policy and full semantic checks.
Do not equate a fake server's accepted request with a real provider's accepted intent.

## Responses, metadata and errors

Crypto/key/policy result objects retain `.proto`; catalogue calls return generated messages.
Metadata retains full provider output and uses protobuf JSON rendering with field names/defaults
(`citius-python-sdk/src/citius_sdk/metadata.py` (`OperationMetadata.proto`, `OperationMetadata.to_dict`)).
Bytes render as protobuf JSON/base64, not raw-byte JSON. Field absence/unknown fields still require the original proto for wire round-tripping.
`.proto` is mutable; a view advertised as read-only is not a frozen message.
Optional messages use HasField and meaningful missing migration/current-state booleans return None
(`citius-python-sdk/src/citius_sdk/services/key_management.py` (`MigrateKeyResult.key_bytes_preserved`, `ValidateKeyOperationResult.current_extractable`)).

The exception map covers UNAUTHENTICATED, PERMISSION_DENIED, NOT_FOUND, INVALID_ARGUMENT,
FAILED_PRECONDITION, UNIMPLEMENTED, DEADLINE_EXCEEDED, UNAVAILABLE and ALREADY_EXISTS.
Other codes fall back to CitiusError (`citius-python-sdk/src/citius_sdk/errors.py` (`from_rpc_error`, `CitiusError`)).
Each exception carries `code` and `message`; mapped errors retain the original AioRpcError as cause.
There is no Op field or grpcio-status/trailer-detail extraction.
Config/path errors are normal ValueError/FileNotFoundError; they are not remote status exceptions.
`from_rpc_error` forwards server details unchanged and is not a secret sanitizer (`citius-python-sdk/src/citius_sdk/errors.py` (`from_rpc_error`)).

## Current API drift, not just package-version drift

- Default Encrypt/Decrypt builders omit the required scope_params arm; sign/verify explicitly set no_context (`citius-python-sdk/src/citius_sdk/services/crypto.py` (`encrypt_request`, `decrypt_request`, `_set_signature_context`); `api/proto/messages/encryption.proto` (`EncryptRequest`, `DecryptRequest`)).
- DigestSign permits omitted hash 0 and OTHER 200; current proto forbids both, removes OID, and DigestVerify uses metadata.digest_hash (`citius-python-sdk/src/citius_sdk/services/crypto.py` (`digest_sign_request`); `api/proto/messages/signing.proto` (`DigestSignRequest`, `DigestVerifyRequest`)).
- The installed pinned metadata descriptor lacks digest_hash. Keeping its proto preserves its snapshot, not a newer named-field API (`citius-python-sdk/src/citius_sdk/version.py`; `api/proto/messages/metadata.proto` (`OperationMetadata.digest_hash`)).
- Builders expose provider_configuration, which current CreateKey/import proto reserves (`citius-python-sdk/src/citius_sdk/services/key_management.py` (`create_key_request`); `api/proto/messages/key_management.proto` (`CreateKeyRequest`, `ImportKeyRequest.unwrapping_key_name`)).
- Views expose extractable while current proto reserves it and reports exportability/generated_in_provider (`citius-python-sdk/src/citius_sdk/services/key_management.py` (`KeyMetadataView.extractable`, `ValidateKeyOperationResult.current_extractable`); `api/proto/messages/key_management.proto` (`KeyMetadata`, `KeyState`)).

Upstream metadata describes additive minor versus breaking major version changes
(`api/proto/messages/metadata.proto` (`OperationMetadata`)).
Check field numbers/oneofs/reservations and artifacts before changing the pin.
Version tests do not establish current Go/Python parity or live-server compatibility.