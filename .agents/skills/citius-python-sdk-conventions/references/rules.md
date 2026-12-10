# Full rule catalogue

Evidence paths are workspace-relative and were verified with `grep -n`.
Snapshot: HEAD `3c961bc`. CI labels describe configured commands, not confirmed hosted run results.

## Layering

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| R1.4 | Keep cross-domain policy, lifecycle/provider orchestration and cryptography out of SDK clients. | `citius-plans/GOLDEN_RULES.md:19`; `citius-python-sdk/IMPLEMENTATION_PLAN.md:284,289`; `citius-python-sdk/src/citius_sdk/services/crypto.py:393` | review |
| PY-SDK-2 | Use asynchronous generated stubs; inject channels, distinguish borrowed/owned lifetime and await close only for owned channels. | `citius-python-sdk/src/citius_sdk/services/crypto.py:357,370,393,427`; `citius-python-sdk/src/citius_sdk/services/discovery.py:29,88` | test/CI (partial); review |

## Contracts and validation

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| R1.10 | Generated API bindings belong upstream, not in src/citius_sdk; never stage generated output or graphify artifacts. | `citius-plans/GOLDEN_RULES.md:25`; `citius-python-sdk/README.md:5`; `citius-python-sdk/IMPLEMENTATION_PLAN.md:284` | review |
| PY-SDK-1 | Keep the API Git pin and compatible distribution version synchronized; check the installed version explicitly and compare wire shape separately. | `citius-python-sdk/pyproject.toml:14`; `citius-python-sdk/src/citius_sdk/version.py:12,25`; `citius-python-sdk/tests/test_version.py:9,17` | test/CI (version only); review |
| PY-SDK-3 | Reject builder structural failures before RPCs, respect required oneofs and intentional presence, and never simulate server results. | `citius-python-sdk/src/citius_sdk/services/crypto.py:39,44,59,121`; `api/proto/messages/encryption.proto:25`; `citius-python-sdk/IMPLEMENTATION_PLAN.md:105` | test/CI (partial); review |
| PY-SDK-4 | Preserve complete response/metadata messages, use HasField for optional messages and pass original metadata to decrypt/verify. | `citius-python-sdk/src/citius_sdk/metadata.py:16,35`; `citius-python-sdk/src/citius_sdk/services/crypto.py:284`; `citius-python-sdk/src/citius_sdk/services/key_management.py:408,538`; `citius-python-sdk/tests/test_crypto.py:106` | test/CI (partial); review |
| R3.2 | Reject unsupported options/fields rather than silently dropping them; document partial parity truthfully. | `citius-plans/GOLDEN_RULES.md:45`; `citius-python-sdk/src/citius_sdk/services/key_management.py:81`; `citius-python-sdk/src/citius_sdk/vocabulary.py:374` | review |
| PY-SDK-12 | Do not add blind mutation retries without an idempotency contract; existing clients dispatch one stub call. | `citius-python-sdk/src/citius_sdk/services/key_management.py:585`; `citius-server/docs/DISTRIBUTED_DEPLOYMENT_PLAN.md:184,232` | review |

## Errors

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| PY-SDK-5 | Normalize AioRpcError via map_rpc_errors/status mapping. Preserve the base fallback and do not turn local config/file errors into remote status failures. | `citius-python-sdk/src/citius_sdk/errors.py:60,73,84,91`; `citius-python-sdk/tests/test_errors.py:35,57`; `citius-python-sdk/tests/test_channel.py:9,18` | test/CI (partial); review |
| R2.3 | Assert exception types and status classifications, not text, for RPC failures. | `citius-plans/GOLDEN_RULES.md:33`; `citius-python-sdk/tests/test_errors.py:38`; `citius-python-sdk/tests/test_crypto.py:132,139` | review |

## Security

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| PY-SDK-6 | TLS defaults on; require a cert/key pair; reject TLS file/hostname settings when disabled. Hostname override is local/test-only. | `citius-python-sdk/src/citius_sdk/config.py:13,15,19,25`; `citius-python-sdk/src/citius_sdk/channel.py:46,53`; `citius-python-sdk/tests/test_config.py:27,32` | test/CI (config only); review |
| PY-SDK-7 | Fetch a token per RPC, replace authorization case-insensitively, preserve other metadata/options and avoid globally fixed multi-user identity. | `citius-python-sdk/src/citius_sdk/auth.py:40,44,45,51`; `citius-python-sdk/tests/test_discovery.py:70,81,82` | test/CI (unary only); review |
| R5.5 | Never log secret material or credential objects; user context is non-secret and deployment credentials use references. | `citius-plans/GOLDEN_RULES.md:70`; `citius-python-sdk/IMPLEMENTATION_PLAN.md:167`; `api/proto/messages/metadata.proto:343`; `api/proto/types/implementation.proto:276,295` | review |

## Tests and checks

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| PY-SDK-9 | Use pytest/pytest-asyncio with local fake servers, ephemeral ports and cleanup; check contract behavior, not mock trivialities. | `citius-python-sdk/pyproject.toml:21,22,29`; `citius-python-sdk/tests/test_discovery.py:57,61,66`; `citius-python-sdk/tests/test_crypto.py:92,106` | test/CI (partial); review |
| PY-SDK-10 | Run the CI install, ruff check, pytest and build commands; report interpreter and blocked/missing checks. | `citius-python-sdk/.github/workflows/ci.yml:16,23,24,25,26` | CI; review |
| R4.4 | Added checks need negative controls and byte-for-byte restoration. | `citius-plans/GOLDEN_RULES.md:57`; `citius-python-sdk/tests/test_version.py:17` | review |
| R4.5 | Do not weaken expectations to pass or edit conformance cases as an agent. | `citius-plans/GOLDEN_RULES.md:58` | review |
| R4.6 | Require independent vectors/interop for cryptographic behavior; fake-server round-trips prove only wrapper/transport behavior. | `citius-plans/GOLDEN_RULES.md:59`; `citius-python-sdk/tests/test_crypto.py:43,54` | review |

## Style, typing and commits

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| PY-SDK-8 | Match annotations to installed generated/runtime types. Do not claim mypy or published typing completeness without the appropriate gate/marker. | `citius-python-sdk/src/citius_sdk/services/key_management.py:130`; `citius-python-sdk/src/citius_sdk/vocabulary.py:253`; `citius-python-sdk/pyproject.toml:26`; verified absence of mypy config and SDK py.typed | review |
| PY-SDK-11 | Retain Ruff E/F/I/UP/B/ASYNC, 100-column profile and py310 target; preserve Python >=3.10 compatibility. Formatting is a separate README check. | `citius-python-sdk/pyproject.toml:12,33,38`; `citius-python-sdk/README.md:67`; `citius-python-sdk/.github/workflows/ci.yml:24` | lint/CI; format: review |
| R6.1 | Comments explain intent, without process/ticket IDs or staged-work narration. | `citius-plans/GOLDEN_RULES.md:76` | review |
| R6.6 | Keep commits scoped; run this repo's CI commands, explicitly stage files, never bypass verification/amend, push only when asked. | `citius-plans/GOLDEN_RULES.md:81`; `citius-python-sdk/.github/workflows/ci.yml:23` | review |

## Golden-rule scope

R2.1/R2.2 are Go domain-service rules, not a requirement to manufacture a Python Op/domain code.
R2.5 is server disclosure policy; do not ask the server to send hidden wrapped causes.
R4.1's t.Run/testify and R6.2's Go ctx signatures are not Python conventions.
Use pytest parametrization and async deadlines instead, preserving the underlying validation principles.
R5.2/R5.3 are core/server policy/export invariants, not client-side certifications.
No core/server depguard, comment-diff or hook enforcement exists in this Python repo.