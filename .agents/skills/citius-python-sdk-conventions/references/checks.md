# Checks and measured baseline

## CI exactly as configured

Workflow: `citius-python-sdk/.github/workflows/ci.yml`.
Triggers: PRs and pushes to main; read-only contents permission (`citius-python-sdk/.github/workflows/ci.yml` (`on`, `permissions`)).
Runner and Python matrix: as pinned in `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.runs-on`, `strategy.matrix.python-version`).
Actions checkout and setup-python are pinned by version tag in the same workflow (`jobs.test.steps`).

| Order | Exact command | Evidence |
|---|---|---|
| 1 | `python -m pip install --disable-pip-version-check ".[test]"` | `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) |
| 2 | `ruff check .` | `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) |
| 3 | `pytest` | `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) |
| 4 | `python -m build` | `citius-python-sdk/.github/workflows/ci.yml` (`jobs.test.steps`) |

The SDK has no Makefile, mypy config, pre-commit configuration or tracked .githooks.
No configured lint-diff, dependency-direction, secret, coverage, conformance or type-checking gate exists.
Hosted CI run results/branch protection were not queried.

## Python/Ruff/pytest configuration

| Setting | Current value | Evidence |
|---|---|---|
| Minimum Python | `requires-python` | `citius-python-sdk/pyproject.toml` (`project`) |
| Packaging | setuptools.build_meta; setuptools>=77 and wheel | `citius-python-sdk/pyproject.toml` (`build-system`) |
| Source discovery | packages under src | `citius-python-sdk/pyproject.toml` (`tool.setuptools.packages.find`) |
| Pytest paths | tests | `citius-python-sdk/pyproject.toml` (`tool.pytest.ini_options`) |
| Async handling | asyncio_mode=auto | `citius-python-sdk/pyproject.toml` (`tool.pytest.ini_options`) |
| Ruff target | `target-version` and `line-length` | `citius-python-sdk/pyproject.toml` (`tool.ruff`) |
| Enabled Ruff families | E, F, I, UP, B, ASYNC | `citius-python-sdk/pyproject.toml` (`tool.ruff.lint`) |

E/F cover enabled pycodestyle/Pyflakes checks; I import sorting; UP modernization;
B bugbear; ASYNC asynchronous-code checks. The configuration does not explicitly enable E501.
Line-length is a profile/formatting setting, not evidence every longer line fails CI.
No project-specific ignore/exclude/depguard rules are configured.

Tests use pytest.mark.asyncio and parametrization; no custom unit/integration/security markers are registered.
`asyncio_default_fixture_loop_scope` is not set; pytest-asyncio emits a deprecation warning.
No timeout plugin or coverage threshold is configured.
`test` extras contain build, pytest, pytest-asyncio and Ruff, not mypy or typing stub packages
(`citius-python-sdk/pyproject.toml` (`project.optional-dependencies`)).

## Documented checks not in CI

README lists:

- `uv run ruff format --check src tests`
- `uv run ruff check src tests`
- `uv run pytest`

Evidence: `citius-python-sdk/README.md` (§ Available service clients; § Test).
Actual command lines: `citius-python-sdk/README.md` (§ Test).
Formatting is a review/local check, not a workflow step.
CI installs with pip; no lock file is tracked.
Do not add invented `make ci`, mypy, pytest marker or format commands to the list of enforced checks.

## Running the checks locally

Run the CI sequence from the repository root with a development environment:

```sh
python -m pip install --disable-pip-version-check ".[test]"
ruff check .
pytest
python -m build
```

Report the interpreter and tool versions you ran with; the SDK pins ranges, not exact versions.

| Check | Last observed result |
|---|---|
| `ruff check .` | Pass |
| `ruff format --check src tests` | Pass |
| `pytest` | Pass; unset async fixture-loop warning |
| `python -m mypy src` | Optional check only: reports errors |
| `python -m build` | Builds sdist and wheel |
| Wheel contents | No `citius_sdk/py.typed`; the source tree also lacks it |

A pass on one local interpreter does not replace the CI matrix.

## Typing baseline

SDK source has annotations but no PEP 561 marker, mypy config/extra or mypy CI step.
The generated dependency ships py.typed and pyi files; that does not type the SDK distribution.
Optional mypy findings include missing grpc/protobuf stub packages, enum int mismatches,
and unresolved generated enum `.ValueType` annotations
(`citius-python-sdk/src/citius_sdk/vocabulary.py` (`SecurityProperties.to_proto`, `ProviderRequirements.to_proto`);
`citius-python-sdk/src/citius_sdk/services/crypto.py` (`digest_sign_request`);
`citius-python-sdk/src/citius_sdk/services/key_management.py` (`list_keys_request`, `migrate_key_request`, `KeyMetadataView.lifecycle_state`)).
Runtime get_type_hints for list_keys_request resolves its lifecycle annotation to int; do not report a runtime NameError.
Optional strict mypy reports more. It is not an acceptance gate.

## Test coverage and omissions

Five service modules each have local fake-server tests. Servers use ephemeral loopback ports and finally cleanup
(`citius-python-sdk/tests/test_discovery.py` (`discovery_server`); `citius-python-sdk/tests/test_crypto.py` (`FakeCryptoService`)).
Tests cover token rotation, missing token/permission errors, response metadata, request wiring,
pagination/migration and matching version checks.
Fake crypto returns prefixed bytes, not cryptographic algorithms (`citius-python-sdk/tests/test_crypto.py` (`FakeCryptoService.Encrypt`, `FakeCryptoService.Sign`)).

Missing: real TLS/mTLS handshake tests, deadline-expiry tests, streaming-interceptor tests,
live Citius/Zitadel integration, KATs and cross-language/current-schema conformance.
`tests/test_channel.py` tests file/marker checks and lazy channel creation, not successful TLS negotiation.
The implementation plan itself records handshake/integration gaps
(`citius-python-sdk/IMPLEMENTATION_PLAN.md` (§ 3. Current state (verified 2026-09-17); § 8. SDK acceptance gate (from Citius UI plan §13.3))).