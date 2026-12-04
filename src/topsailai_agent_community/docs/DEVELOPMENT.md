---
maintainer: AI
author: DawsonLin
---

# Development Guide

How to set up, build, run, and test the Agent Community service.

Architecture, database schema, message bus topics, and the agent triggering rules
are documented in the project README at `../README.md`. This guide does not repeat
them.

## Prerequisites

| Dependency | Version | Notes |
|---|---|---|
| Go | 1.25+ | Builds the server and the terminal clients |
| PostgreSQL | 14+ | Stores groups, members, messages, accounts, keys, audit records |
| NATS Server | 2.14+ | JetStream must be enabled |
| Python | 3.10+ | Runs the integration suite |

Both PostgreSQL and NATS are external. Nothing is bundled and no container setup
is provided.

## Build

```bash
make build          # server, cli, cli-chat, natsctl
make build-server
make build-cli
make build-cli-chat
make build-natsctl
```

Output lands in `bin/`, which is excluded from version control.

## Run

Foreground:

```bash
make run
./bin/acs-server
```

Daemon mode:

```bash
./bin/acs-server start
./bin/acs-server stop
./bin/acs-server restart
```

| Item | Location |
|---|---|
| Log file | `{ACS_HOME}/log/agent_community.log` |
| PID file | `{ACS_HOME}/run/agent_community.pid` |
| `ACS_HOME` | `TOPSAILAI_HOME` when set, otherwise `/topsailai` |

Shutdown is graceful on SIGTERM with a 15 second budget, falls back to SIGKILL,
and clears a stale PID file when it finds a dead process.

Configuration keys are listed in `Environment_Variables.md`.

## Test

```bash
make test                 # Go unit tests
go test -race ./...       # with race detection
make test-integration     # Python integration suite
cd tests/integration && pytest --color=no -v
```

The integration suite starts the real server and drives it over HTTP, so
PostgreSQL and NATS must be reachable first.

Manual scenarios live in `cases/`. `cases/TestCase_manual_api.md` covers the HTTP
interface and the `TestCase_manual_cli_*.md` files cover the terminal client.

## Terminal client

```bash
./bin/acs-cli
./bin/acs-cli -api-base http://localhost:7370
./bin/acs-cli -nats-url nats://localhost:4222
```

| Command | Description |
|---|---|
| `/group:list` | List all groups |
| `/group:create` | Create a new group |
| `/group:enter` | Enter a group chat |
| `/group:leave` | Leave the current group |
| `/member:list` | List group members |
| `/member:add` | Add a member to a group |
| `/help` | Show help |
| `exit` / `quit` | Exit |

## Code organization

- Business logic lives in `internal/` packages.
- HTTP handlers are split into `handlers/` and `middleware/`.
- Persistence uses GORM with auto-migration.
- The message bus is abstracted behind `internal/nats`.

## Adding a feature

1. Document it in `features/feature-<name>.md`.
2. Implement it in the appropriate `internal/` package.
3. Register endpoints in `internal/api/router.go`.
4. Add unit tests beside the source.
5. Add integration tests under `tests/integration/`.
6. Record non-test changes in `issues/issue-<description>.md`.

## Generated secrets

When `ACS_ACCOUNT_ADMIN_API_KEY` or `ACS_ACCOUNT_MANAGER_API_KEY` is unset, the
service generates a key and writes it in plaintext to `ACS_ACCOUNT_ADMIN_API_KEY.acs`
or `ACS_ACCOUNT_MANAGER_API_KEY.acs` in the working directory. Those files are
excluded from version control. Treat them as secrets.

## See also

- `../README.md` — architecture, schema, message bus, triggering rules
- `API.md` — endpoint reference
- `Environment_Variables.md` — configuration keys
- `FAQ.md` — recurring questions
- `../ORIGIN.md` — original design notes
- `../ORIGIN_CLI.md` — terminal client design notes
