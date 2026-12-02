[![CI](https://github.com/zhangyaoxing/mongo-atlas-sdk/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/zhangyaoxing/mongo-atlas-sdk/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/pyatlassdk)](https://pypi.org/project/pyatlassdk/)

# mongo-atlas-sdk

Generator and CLI that turn official MongoDB Atlas OpenAPI documents into Python SDKs. The generated SDKs are published together as [pyatlassdk](https://pypi.org/project/pyatlassdk/):

- Atlas Administration API v2
- Atlas App Services Admin API v3
- Atlas Status API v2

## Requirements

- Python 3.10+
- [uv](https://docs.astral.sh/uv/)

## Quick start

```bash
uv sync
make pipeline   # crawl -> normalize -> generate all three SDKs
```

## Commands

| Command                       | Description                              |
| ----------------------------- | ---------------------------------------- |
| `make install` / `uv sync`    | Install dependencies                     |
| `make lint` / `make format`   | Run or apply ruff                        |
| `make typecheck`              | Run mypy in strict mode                  |
| `make test` / `make coverage` | Run pytest                               |
| `make check`                  | Run the same checks as CI                |
| `make build`                  | Build the generator package into `dist/` |
| `make crawl`                  | Fetch all three API documents            |
| `make normalize`              | Normalize all three API documents        |
| `make pygen`                  | Generate all three Python SDKs           |
| `make pipeline`               | Run crawl, normalize and generate        |

Use the CLI to work on one API at a time:

```bash
uv run mongo-atlas crawl --api app
uv run mongo-atlas normalize --api app
uv run mongo-atlas pygen --api app
```

`--api` accepts `admin`, `app`, or `status`.

## API targets

| API                         | OpenAPI document                                                            | Version | Crawl output                 |
| --------------------------- | --------------------------------------------------------------------------- | ------- | ---------------------------- |
| Atlas Administration API v2 | `https://www.mongodb.com/docs/api/doc/atlas-admin-api-v2.json`              | 3.0.1   | `.data/api_docs.json`        |
| App Services Admin API v3   | `https://www.mongodb.com/docs/api/doc/atlas-app-services-admin-api-v3.json` | 3.1.0   | `.data/api_docs.app.json`    |
| Atlas Status API v2         | `https://www.mongodb.com/docs/api/doc/cloud-status.json`                    | 3.0.3   | `.data/api_docs.status.json` |

`make crawl` downloads each document and writes the raw intermediate JSON. It does not need Atlas credentials.

`make normalize` resolves `$ref`/`allOf` and writes `.data/normalized_api_docs*.json`. The App Services normalizer also handles OpenAPI 3.1 `const`, `type: "null"`, and nested refs such as `#/components/schemas/Logs/API`.

## Generated SDKs

The output lives in the [pyatlassdk](https://github.com/zhangyaoxing/pyatlassdk) submodule, one package per API:

| API                         | Package             | Client                | Authentication            |
| --------------------------- | ------------------- | --------------------- | ------------------------- |
| Atlas Administration API v2 | `pyatlassdk.admin`  | `AtlasAdminClient`    | Digest keys or OAuth 2.0  |
| App Services Admin API v3   | `pyatlassdk.app`    | `AtlasAppAdminClient` | Bearer token or `login()` |
| Atlas Status API v2         | `pyatlassdk.status` | `AtlasStatusClient`   | None                      |

Current output:

- Admin: 1,079 models, 59 resource classes, 542 methods
- App Services: 253 models, 30 resource classes, 181 methods
- Status: 12 models, 4 resource classes, 8 methods

The root `pyatlassdk/__init__.py` re-exports all three clients:

```python
from pyatlassdk import AtlasAdminClient, AtlasAppAdminClient, AtlasStatusClient
```

Generation rules:

- object schemas become pydantic v2 models; enums, unions and map schemas are rendered as typed aliases or `dict[str, T]`
- fields are snake_case with Atlas wire-name aliases
- Admin methods send each endpoint's versioned `Accept` header; App and Status use `application/json`
- empty 2xx responses return `None`; gzip downloads return `bytes`, CSV/text return `str`
- explicit `None` fields serialize as JSON `null`; unset fields are omitted
- 3xx responses raise `AtlasApiError`
- generated clients read `MONGO_ATLAS_*` credentials and load the nearest `.env`
- method docstrings wrap at 88 columns and link to the official operation page

See the [pyatlassdk README](pyatlassdk/README.md) for usage, examples and environment variables.

## Project layout

```text
.
├── pyatlassdk/                 # submodule with generated SDKs
│   ├── __init__.py             # hand-maintained exports
│   ├── admin/                  # generated
│   ├── app/                    # generated
│   └── status/                 # generated
├── src/mongo_atlas_sdk/
│   ├── apis.py                 # API targets and docs URLs
│   ├── cli.py                  # mongo-atlas command
│   ├── config.py               # generator settings
│   ├── crawler/                # OpenAPI -> raw JSON
│   ├── normalizer/             # raw JSON -> normalized JSON
│   └── generator/python/       # Jinja2 templates and renderers
├── tests/
├── .data/                      # crawl artifacts (git-ignored)
├── Makefile
└── pyproject.toml
```

## Configuration

The generator CLI reads `MONGO_ATLAS_PUBLIC_KEY`, `MONGO_ATLAS_PRIVATE_KEY`, `MONGO_ATLAS_BASE_URL` and `LOG_LEVEL` from exported environment variables. It does **not** load `.env` automatically. The generated SDK does load `.env`; see [pyatlassdk Configuration](pyatlassdk/README.md#configuration).

```bash
uv run mongo-atlas config
uv run mongo-atlas config --show-secrets
```

## Development

```bash
make check
make test
uv run pre-commit run --all-files
```

## Publishing

The SDK is published from the `pyatlassdk/` repository. Bump `pyproject.toml`, commit and push a tag matching the version, then publish a GitHub Release; `.github/workflows/release.yml` builds and publishes to PyPI through trusted publishing.

The generator itself can be built with `make build`; it is not part of the PyPI SDK release.
