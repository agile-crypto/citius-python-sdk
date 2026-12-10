# Checks and measured baseline

## CI exactly as configured

Workflow: `citius-python-sdk/.github/workflows/ci.yml`.
Triggers: PRs and pushes to main; read-only contents permission (`:3,8`).
Runner: Ubuntu latest. Python matrix: 3.10 and 3.12 (`citius-python-sdk/.github/workflows/ci.yml:13,16`).
Actions: checkout@v6 and setup-python@v6 (`:19,20`).

| Order | Exact command | Evidence |
|---|---|---|
| 1 | `python -m pip install --disable-pip-version-check ".[test]"` | `citius-python-sdk/.github/workflows/ci.yml:23` |
| 2 | `ruff check .` | `citius-python-sdk/.github/workflows/ci.yml:24` |
| 3 | `pytest` | `citius-python-sdk/.github/workflows/ci.yml:25` |
| 4 | `python -m build` | `citius-python-sdk/.github/workflows/ci.yml:26` |

The SDK has no Makefile, mypy config, pre-commit configuration or tracked .githooks.
No configured lint-diff, dependency-direction, secret, coverage, conformance or type-checking gate exists.
Hosted CI run results/branch protection were not queried.

## Python/Ruff/pytest configuration

| Setting | Current value | Evidence |
|---|---|---|
| Minimum Python | >=3.10 | `citius-python-sdk/pyproject.toml:12` |
| Packaging | setuptools.build_meta; setuptools>=77 and wheel | `citius-python-sdk/pyproject.toml:1` |
| Source discovery | packages under src | `citius-python-sdk/pyproject.toml:26` |
| Pytest paths | tests | `citius-python-sdk/pyproject.toml:31` |
| Async handling | asyncio_mode=auto | `citius-python-sdk/pyproject.toml:30` |
| Ruff target | py310, line-length=100 | `citius-python-sdk/pyproject.toml:33` |
| Enabled Ruff families | E, F, I, UP, B, ASYNC | `citius-python-sdk/pyproject.toml:38` |

E/F cover enabled pycodestyle/Pyflakes checks; I import sorting; UP modernization;
B bugbear; ASYNC asynchronous-code checks. The configuration does not explicitly enable E501.
Line-length is a profile/formatting setting, not evidence every >100-character line fails CI.
No project-specific ignore/exclude/depguard rules are configured.

Tests use pytest.mark.asyncio and parametrization; no custom unit/integration/security markers are registered.
`asyncio_default_fixture_loop_scope` is not set; pytest-asyncio emits a deprecation warning.
No timeout plugin or coverage threshold is configured.
`test` extras contain build, pytest, pytest-asyncio and Ruff, not mypy or typing stub packages
(`citius-python-sdk/pyproject.toml:18`).

## Documented checks not in CI

README lists:

- `uv run ruff format --check src tests`
- `uv run ruff check src tests`
- `uv run pytest`

Evidence: `citius-python-sdk/README.md:63,64,65`.
Actual command lines: `citius-python-sdk/README.md:67,68,69`.
Formatting is a review/local check, not a workflow step.
CI installs with pip rather than using uv.lock.
Do not add invented `make ci`, mypy, pytest marker or format commands to the list of enforced checks.

## Running the checks locally

Run the CI sequence from the repository root with a development environment:

```sh
python -m pip install --disable-pip-version-check ".[test]"
ruff check .
pytest
python -m build
```

The observed baseline used Python 3.14.7, citius-api-python 0.0.0.dev0+717efdb1cfbc, grpcio 1.86.0,
pytest 9.2.0, pytest-asyncio 1.5.0, Ruff 0.17.6, mypy 2.4.1, build 1.6.1.
These are observed versions, not exact dependency pins declared by the SDK.

| Check | Result |
|---|---|
| `ruff check .` | Pass |
| `ruff format --check src tests` | Pass, 27 files already formatted |
| `pytest` | 111 passed; unset async fixture-loop warning |
| `python -m mypy src` | Optional check only: 23 errors in 11 files, 15 source files checked |
| `python -m build` | Successful sdist+wheel, rc=0 |
| Wheel contents | 20 files, no citius_sdk/py.typed; source tree also lacks it |

Installing the test extra succeeded.
Python 3.10/3.12 matrix execution remains unconfirmed; a 3.14 pass is not a substitute for that matrix.

## Typing baseline

SDK source has annotations but no PEP 561 marker, mypy config/extra or mypy CI step.
The generated dependency has py.typed and 28 pyi files; that does not type the SDK distribution.
Optional mypy findings include missing grpc/protobuf stub packages, enum int mismatches,
and unresolved generated enum `.ValueType` annotations
(`citius-python-sdk/src/citius_sdk/vocabulary.py:253,254,291`;
`citius-python-sdk/src/citius_sdk/services/crypto.py:225`;
`citius-python-sdk/src/citius_sdk/services/key_management.py:130,171,274`).
Runtime get_type_hints for list_keys_request resolves its lifecycle annotation to int; do not report a runtime NameError.
Optional strict mypy reported 42 errors. It is not an acceptance gate.

## Test coverage and omissions

Five service modules each have local fake-server tests. Servers use ephemeral loopback ports and finally cleanup
(`citius-python-sdk/tests/test_discovery.py:57,61,66`; `citius-python-sdk/tests/test_crypto.py:75`).
Tests cover token rotation, missing token/permission errors, response metadata, request wiring,
pagination/migration and matching version checks.
Fake crypto returns prefixed bytes, not cryptographic algorithms (`citius-python-sdk/tests/test_crypto.py:43,54`).

Missing: real TLS/mTLS handshake tests, deadline-expiry tests, streaming-interceptor tests,
live Citius/Zitadel integration, KATs and cross-language/current-schema conformance.
`tests/test_channel.py` tests file/marker checks and lazy channel creation, not successful TLS negotiation.
The implementation plan itself records handshake/integration gaps
(`citius-python-sdk/IMPLEMENTATION_PLAN.md:74,75,274,276,277`).