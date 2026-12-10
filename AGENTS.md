# citius-python-sdk

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). -->

- **Purpose:** async Python client SDK for Citius (distribution `citius-python-sdk`, import `citius_sdk`). It wraps gRPC channels, TLS, per-RPC bearer tokens, deadlines and error mapping. `citius-ui` is its main user.
- **Layout:**
  - `src/citius_sdk/services/` - the five clients: `DiscoveryClient`, `ProviderClient`, `CryptoClient`, `KeyManagementClient`, `CryptoPolicyClient`, plus request builders.
  - `src/citius_sdk/config.py`, `channel.py`, `auth.py` - `ClientConfig`/`TLSConfig`, `create_channel`, `TokenProvider` and bearer interceptors.
  - `src/citius_sdk/errors.py` - `CitiusError` hierarchy and `map_rpc_errors`.
  - `src/citius_sdk/vocabulary.py`, `params.py`, `metadata.py` - intent vocabulary, operation parameters, `OperationMetadata` view.
  - `src/citius_sdk/version.py` - check against the installed `citius-api-python`.
  - `tests/` - pytest suite with local fake gRPC servers.
- **Build and test:** `.github/workflows/ci.yml` runs on Python 3.10 and 3.12: `python -m pip install ".[test]"`, `ruff check .`, `pytest`, `python -m build`. There is no Makefile. Install needs git access to GitHub for `citius-api-python`. No running server or Zitadel is needed.
- **Uses / used by:** uses `citius-api-python` (generated `citius_api` messages and stubs), pinned to a commit in `pyproject.toml:14`. Used by `citius-ui`, which includes this repo as a git submodule.
- **Pitfalls:**
  - The bindings pin (`pyproject.toml:14`) and the recorded version (`src/citius_sdk/version.py:12`) must change together; `tests/test_version.py:9` fails otherwise.
  - `README.md:67` gives `uv run` commands and `ruff format --check`; CI uses pip and does not check formatting (`.github/workflows/ci.yml:23`). There is no `uv.lock`.
  - A client made with `connect()` owns and closes its channel; one built on an existing channel does not close it (`src/citius_sdk/services/discovery.py:34`, `:52`, `:90`).
  - Key establishment and streaming crypto have no client yet (`src/citius_sdk/services/__init__.py:3`).
  - CI tests Python 3.10; keep 3.10 syntax (`pyproject.toml:35`).
- **Ask the graph:**
  - `graphify query "how is the bearer token attached to each RPC" --budget 1500`
  - `graphify explain "create_channel()"`
  - `graphify explain "map_rpc_errors()"`

Hard rules: see the `citius-python-sdk-conventions` skill `RULES.md`.

<!-- factory-console:skills -->
## Project knowledge

- Design goals of Citius-Agent-Project: [citius-plans/DESIGN_GOALS.md](https://github.com/agile-crypto/citius-plans/blob/HEAD/DESIGN_GOALS.md). Read them before you plan, spec or review a change.
- This repo in Citius-Agent-Project: Async Python client SDK for the Citius services.. Uses `citius-api-python`. Used by `citius-ui`.
- People own the "About this repo" section of this file, outside these markers: purpose, layout, build and test, pitfalls.
- Find your way with the code graph before grepping: `graphify update .`, then `graphify query "..."` (`code-graph` skill). `graphify-out/` is local: never commit it.
- Learned something that will still be true next month? Propose it by a small docs-only pull request: facts about this repo go in "About this repo" (outside these markers, which the console rewrites), goals and decisions in the design goals file. Agent memory holds only short working notes.

## Skills

People and agents working here use these skills, kept in `.agents/skills/`. The factory console
installs and updates them from the project's catalog by pull request; change them there, not in this repo.

- `agilecrypto-contracts`: Use before planning, changing or reviewing a Citius interface that crosses repositories: public, provider or storage protobufs, generated bindings, SDK and C consumers, gRPC error mapping and golden rules R1–R6.
- `citius-proto-sync`: Synchronize Citius protobuf contracts, generated Go/Python binding releases and consumers after a public API, provider or storage proto change. Use to review generation, publishing order, import paths, compatibility and source/output drift.
- `citius-python-sdk-conventions`: Use before changing, reviewing or planning the async Citius Python SDK: generated gRPC wrappers, intent vocabulary, exceptions, TLS and per-call credentials, deadlines, typing, pytest and CI checks.
- `code-graph`: Use before grepping or reading many files in a repo: build or refresh the repo's graphify knowledge graph and ask it where something is defined, who calls it, what a change affects and how a flow runs; then read only what it points to.
- `factory-knowledge`: Use at the start of every card and whenever you are unsure what a project wants: where the project's design goals, each repo's facts and rules, the card's own history and your notes live, which one wins, and how to change what agents know (by pull request, never by memory).
- `intent-api-design`: Review Citius RPC, message, domain and SDK changes against the intent-based API: scopes, typed parameters, templates, properties, policy and metadata. Use before planning or reviewing public cryptographic contracts and their consumers.

## Rules

Hard rules for this repo. Each skill's `references/` folder holds the evidence and the exceptions.

### Citius Python SDK hard rules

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

More rules: `.agents/skills/agilecrypto-contracts/RULES.md`.
<!-- /factory-console:skills -->
