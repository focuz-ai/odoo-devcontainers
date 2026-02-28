# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

VS Code devcontainer configuration for Odoo 19 development. Provides a reproducible Docker-based environment with PostgreSQL, pgAdmin, and all Odoo build dependencies pre-installed.

Odoo source and enterprise addons are **not in this repo** — they are bind-mounted read-only from the host into the container at `/workspace/odoo` and `/workspace/enterprise`.

## Container Stack (docker-compose)

| Service | Container | Image | Host Port | Notes |
|---------|-----------|-------|-----------|-------|
| odoo | `odoo_19_dev` | Custom (Dockerfile) | 8069, 8071, 8072 | Python 3.12, workspace at `/workspace`, runs as `odoo` user |
| pgdb | `pgdb` | postgres:17.0 | 6432→5432 | Password: `admin` |
| pgadmin | `pgadmin` | dpage/pgadmin4 | 9085→80 | admin@example.com / admin |

All services share the `shared-net` external Docker network (must be created before starting: `docker network create shared-net`).

## Host Configuration

Set Odoo source paths in `.devcontainer/.env`:
```
ODOO_SERVER=/path/to/odoo-community-source
ENTERPRISE_ADDONS=/path/to/odoo-enterprise-source
```

## Python Environment

- Python 3.12, managed with **uv** (`pyproject.toml` + `uv.lock`)
- Virtual env at `/workspace/.venv` (set via `UV_PROJECT_ENVIRONMENT` in Dockerfile)
- Linting: **ruff** (in pyproject.toml dependencies)

## Common Commands

All commands run inside the devcontainer at `/workspace`:

```bash
# Sync Python environment
uv sync

# Install Odoo's own requirements
uv pip install -r odoo/requirements.txt

# Start Odoo server
python odoo/odoo-bin -c odoo.conf

# Start Odoo with a specific database
python odoo/odoo-bin -c odoo.conf -d <dbname>

# Install/update a module
python odoo/odoo-bin -c odoo.conf -d <dbname> -i <module_name>
python odoo/odoo-bin -c odoo.conf -d <dbname> -u <module_name>

# Run tests for a module (--stop-after-init is required to exit after tests)
python odoo/odoo-bin -c odoo.conf -d <dbname> --test-enable --test-tags /<module_name> --stop-after-init

# Run a specific test class or method
python odoo/odoo-bin -c odoo.conf -d <dbname> --test-enable --test-tags /<module_name>:TestClassName.test_method_name --stop-after-init
```

## Key Configuration

- **odoo.conf** — Addons path: `/workspace/enterprise,/workspace/odoo/addons`. DB host: `pgdb`, user/password: `odoo`/`odoo`.
- **Dockerfile** — Two-stage build: installs system deps (wkhtmltopdf, rtlcss, postgresql-client, zsh) then sets up uv and the `odoo` user (UID 1000).
- **devcontainer.json** — VS Code extensions for Python, Odoo, XML, ruff. Remote user is `odoo`.

## Odoo Development Conventions

- Modules live in addons directories. Each module has `__manifest__.py` and `__init__.py`.
- Models inherit from `odoo.models.Model` (or `TransientModel`, `AbstractModel`). Fields are class attributes using `fields.*`.
- Views are XML files in `views/` directories. Security rules in `security/ir.model.access.csv`.
- Business logic goes in model methods. Use `self.env` to access the ORM environment.
