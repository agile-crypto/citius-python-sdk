# Full rule catalogue

Evidence paths are workspace-relative. CI labels describe configured commands, not confirmed hosted run results.

## Layering

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| R1.4 | Keep cross-domain policy, lifecycle/provider orchestration and cryptography out of SDK clients. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 9. Out of scope); `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.encrypt`) | review |
| PY-SDK-2 | Use asynchronous generated stubs; inject channels, distinguish borrowed/owned lifetime and await close only for owned channels. | `citius-python-sdk/src/citius_sdk/services/crypto.py` (`CryptoClient.__init__`, `CryptoClient.connect`, `CryptoClient.encrypt`, `CryptoClient.close`); `citius-python-sdk/src/citius_sdk/services/discovery.py` (`DiscoveryClient.__init__`, `DiscoveryClient.close`) | test/CI (partial); review |

## Contracts and validation

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| R1.10 | Generated API bindings belong upstream, not in src/citius_sdk; never stage generated output or graphify artifacts. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/README.md` (§ citius-python-sdk); `citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 9. Out of scope) | review |
| PY-SDK-1 | Keep the API Git pin and compatible distribution version synchronized; check the installed version explicitly and compare wire shape separately. | `citius-python-sdk/pyproject.toml` (`project`); `citius-python-sdk/src/citius_sdk/version.py` (`check_api_compatibility`); `citius-python-sdk/tests/test_version.py` (`test_installed_matches_recorded_pin`, `test_check_api_compatibility_rejects_drift`) | test/CI (version only); review |
| PY-SDK-3 | Reject builder structural failures before RPCs, respect required oneofs and intentional presence, and never simulate server results. | `citius-python-sdk/src/citius_sdk/services/crypto.py` (`_require`, `_raise_if_invalid`, `encrypt_request`, `_set_signature_context`); `api/proto/messages/encryption.proto` (`EncryptRequest`); `citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 4. Generated API surface (from `citius_api`)) | test/CI (partial); review |
| PY-SDK-4 | Preserve complete response/metadata messages, use HasField for optional messages and pass original metadata to decrypt/verify. | `citius-python-sdk/src/citius_sdk/metadata.py` (`OperationMetadata.proto`, `OperationMetadata.to_dict`); `citius-python-sdk/src/citius_sdk/services/crypto.py` (`EncryptResult.metadata`); `citius-python-sdk/src/citius_sdk/services/key_management.py` (`MigrateKeyResult.key_bytes_preserved`, `ValidateKeyOperationResult.current_extractable`); `citius-python-sdk/tests/test_crypto.py` (`test_sign_then_verify_uses_returned_metadata`) | test/CI (partial); review |
| R3.2 | Reject unsupported options/fields rather than silently dropping them; document partial parity truthfully. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/src/citius_sdk/services/key_management.py` (`create_key_request`); `citius-python-sdk/src/citius_sdk/vocabulary.py` (`build_scope_spec`) | review |
| PY-SDK-12 | Do not add blind mutation retries without an idempotency contract; existing clients dispatch one stub call. | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`KeyManagementClient.create_key`) | review |

## Errors

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| PY-SDK-5 | Normalize AioRpcError via map_rpc_errors/status mapping. Preserve the base fallback and do not turn local config/file errors into remote status failures. | `citius-python-sdk/src/citius_sdk/errors.py` (`AlreadyExistsError`, `from_rpc_error`, `map_rpc_errors`, `map_rpc_errors.wrapper`); `citius-python-sdk/tests/test_errors.py` (`test_from_rpc_error_maps_status_codes`, `test_map_rpc_errors_converts_aio_rpc_error`); `citius-python-sdk/tests/test_channel.py` (`test_create_channel_rejects_ca_file_without_pem`, `test_create_channel_rejects_missing_ca_file`) | test/CI (partial); review |
| R2.3 | Assert exception types and status classifications, not text, for RPC failures. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/tests/test_errors.py` (`test_from_rpc_error_maps_status_codes`); `citius-python-sdk/tests/test_crypto.py` (`test_missing_token_raises_authentication_error`, `test_denied_key_raises_permission_denied`) | review |

## Security

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| PY-SDK-6 | TLS defaults on; require a cert/key pair; reject TLS file/hostname settings when disabled. Hostname override is local/test-only. | `citius-python-sdk/src/citius_sdk/config.py` (`TLSConfig`, `TLSConfig.__post_init__`); `citius-python-sdk/src/citius_sdk/channel.py` (`create_channel`); `citius-python-sdk/tests/test_config.py` (`test_tls_config_rejects_partial_client_credentials`, `test_tls_config_rejects_options_when_disabled`) | test/CI (config only); review |
| PY-SDK-7 | Fetch a token per RPC, replace authorization case-insensitively, preserve other metadata/options and avoid globally fixed multi-user identity. | `citius-python-sdk/src/citius_sdk/auth.py` (`_with_bearer_metadata`); `citius-python-sdk/tests/test_discovery.py` (`test_list_templates_fetches_and_attaches_token_for_each_rpc`) | test/CI (unary only); review |
| R5.5 | Never log secret material or credential objects; user context is non-secret and deployment credentials use references. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 6.1 Error normalization (`errors.py`)); `api/proto/messages/metadata.proto` (`OperationMetadata`); `api/proto/types/implementation.proto` (`ProviderRequirements`, `ProviderInstance`) | review |

## Tests and checks

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| PY-SDK-9 | Use pytest/pytest-asyncio with local fake servers, ephemeral ports and cleanup; check contract behavior, not mock trivialities. | `citius-python-sdk/pyproject.toml` (`project.optional-dependencies`, `tool.pytest.ini_options`); `citius-python-sdk/tests/test_discovery.py` (`discovery_server`); `citius-python-sdk/tests/test_crypto.py` (`test_encrypt_decrypt_round_trip`, `test_sign_then_verify_uses_returned_metadata`) | test/CI (partial); review |
| PY-SDK-10 | Run the CI install, ruff check, pytest and build commands; report interpreter and blocked/missing checks. | `citius-python-sdk/.github/workflows/ci.yml` (`strategy.matrix.python-version`, `jobs.test.steps`) | CI; review |
| R4.4 | Added checks need negative controls and byte-for-byte restoration. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/tests/test_version.py` (`test_check_api_compatibility_rejects_drift`) | review |
| R4.5 | Do not weaken expectations to pass or edit conformance cases as an agent. | `citius-plans/GOLDEN_RULES.md` | review |
| R4.6 | Require independent vectors/interop for cryptographic behavior; fake-server round-trips prove only wrapper/transport behavior. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/tests/test_crypto.py` (`FakeCryptoService.Encrypt`, `FakeCryptoService.Sign`) | review |

## Style, typing and commits

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| PY-SDK-8 | Match annotations to installed generated/runtime types. Do not claim mypy or published typing completeness without the appropriate gate/marker. | `citius-python-sdk/src/citius_sdk/services/key_management.py` (`list_keys_request`); `citius-python-sdk/src/citius_sdk/vocabulary.py` (`SecurityProperties.to_proto`); `citius-python-sdk/pyproject.toml` (`tool.setuptools.packages.find`); verified absence of mypy config and SDK py.typed | review |
| PY-SDK-11 | Retain the Ruff profile (`tool.ruff`, `tool.ruff.lint`) and the `requires-python` floor in `pyproject.toml`. Formatting is a separate README check. | `citius-python-sdk/pyproject.toml` (`project`, `tool.ruff`, `tool.ruff.lint`); `citius-python-sdk/README.md` (§ Test); `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) | lint/CI; format: review |
| R6.1 | Comments explain intent, without process/ticket IDs or staged-work narration. | `citius-plans/GOLDEN_RULES.md` | review |
| R6.6 | Keep commits scoped; run this repo's CI commands, explicitly stage files, never bypass verification/amend, push only when asked. | `citius-plans/GOLDEN_RULES.md`; `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) | review |

## Golden-rule scope

R2.1/R2.2 are Go domain-service rules, not a requirement to manufacture a Python Op/domain code.
R2.5 is server disclosure policy; do not ask the server to send hidden wrapped causes.
R4.1's t.Run/testify and R6.2's Go ctx signatures are not Python conventions.
Use pytest parametrization and async deadlines instead, preserving the underlying validation principles.
R5.2/R5.3 are core/server policy/export invariants, not client-side certifications.
No core/server depguard, comment-diff or hook enforcement exists in this Python repo.