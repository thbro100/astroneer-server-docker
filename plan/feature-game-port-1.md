---
goal: Configure the Astroneer game port through .env
version: 1
date_created: 2027-01-01
last_updated: 2027-01-01
owner: Project maintainers
status: In progress
tags: [feature, configuration, docker]
---

# Introduction

![Status: In progress](https://img.shields.io/badge/status-In%20progress-yellow)

Allow an operator to set `GAME_PORT=9000` in the project's `.env` file and run `docker compose up -d` to publish UDP port 9000 and configure Astroneer to listen on port 9000. Omitted or empty values retain port 8777. Phases 1 and 2 are implemented; Phase 3 verification is pending.

Original behavior: `scripts/functions.sh:72`, in `build_settings()`, writes the literal `8777` to `[URL] Port` in `$SERVER_DIR/Astro/Saved/Config/WindowsServer/Engine.ini`. `docker-compose.yml:11` publishes `8777:8777/udp`, and its `env_file` loads `.env.example`. README examples instead load `.env`. `Dockerfile:71` declares static exposed ports.

Research: Abiotic Factor and Satisfactory declare `GAME_PORT` in their environment examples. Valheim uses `PORT` and passes it to its server command. The reviewed Satisfactory and Valheim Compose files publish fixed port numbers and load `.env.example`. Adopt the `GAME_PORT` naming convention, while extending Compose to support the requested single-file configuration. See section 8 for the reviewed sources.

## 1. Requirements & Constraints

- **REQ-001**: Use the variable `GAME_PORT`; default to 8777 when unset or empty, including for direct `docker run` usage with existing environment files.
- **REQ-002**: With `GAME_PORT=9000` in `.env`, the supplied Compose service must publish `9000:9000/udp` and pass `GAME_PORT=9000` to the container. No edits to Compose or the INI file are required.
- **REQ-003**: Apply the effective port through the existing `crud_wrapper Engine.ini URL Port` call on each normal startup, including when reusing persisted server files.
- **REQ-004**: Document the accepted operating input as a decimal UDP port from 1 through 65535. Dedicated input-validation behavior is outside this feature's scope; do not add a validation framework.
- **CON-001**: Preserve existing server installation, backup, ownership, and startup behavior. Add no query-port feature, separate host-port variable, or dependencies.
- **CON-002**: Keep Dockerfile `EXPOSE` as static metadata. It does not determine the game listener or restrict explicit published ports; do not add build-time port arguments.
- **PAT-001**: Follow the existing shell default pattern (`${VARIABLE:-default}`) and existing INI-writing helper rather than introducing a second configuration path.
- **SEC-001**: Keep `.env` ignored and do not commit credentials or operator configuration. Create `.env` from the example only when absent; never overwrite an existing file.

## 2. Implementation Steps

### Implementation Phase 1

- **GOAL-001**: Wire the environment setting through runtime configuration and Docker publishing. Tasks in this phase may be performed independently; completion requires all three changes.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | In `scripts/functions.sh`, inside `build_settings()`, replace only the game-port argument `"8777"` with `"${GAME_PORT:-8777}"` in the existing `crud_wrapper Engine.ini URL Port` call. | Yes | 2027-01-01 |
| TASK-002 | Add `GAME_PORT=8777` to `.env.example` beside the server settings. Add a comment identifying it as the UDP game port. | Yes | 2027-01-01 |
| TASK-003 | In `docker-compose.yml`, replace the fixed port entry with `"${GAME_PORT:-8777}:${GAME_PORT:-8777}/udp"`; change `env_file` from `.env.example` to `.env`; add `environment` mapping `GAME_PORT: "${GAME_PORT:-8777}"`. The explicit mapping keeps container and published ports aligned when a shell variable overrides `.env`. Preserve all unrelated service settings. | Yes | 2027-01-01 |

### Implementation Phase 2

- **GOAL-002**: Document a complete operator workflow. Depends on Phase 1; completion requires the README examples to match the implemented configuration.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-004 | In `README.md`, add `GAME_PORT` with default 8777 to the environment table. Update the Compose example to use the port interpolation and explicit environment mapping from TASK-003, retaining `env_file: .env`. Explain that `.env` must be copied from `.env.example` and that shell `GAME_PORT` overrides the file for Compose. | Yes | 2027-01-01 |
| TASK-005 | In `README.md`, add an example setting `GAME_PORT=9000` in `.env` and applying it with `docker compose up -d` (use `--build` when testing local script changes). Explain that port changes require container recreation; `docker compose restart` cannot update published ports or the container environment. Update port-forwarding guidance to use the selected UDP port, default 8777. | Yes | 2027-01-01 |
| TASK-006 | In `README.md`, preserve the existing default `docker run` example and add a custom-port example using `--env-file .env -e GAME_PORT=9000 -p 9000:9000/udp` with the same image and volume options. Explain that `docker run --env-file` passes settings to the container but does not interpolate its `-p` argument; the published port must match the selected game port. Do not recommend sourcing the entire `.env` file as shell code. | Yes | 2027-01-01 |

### Implementation Phase 3

- **GOAL-003**: Verify default compatibility and custom-port behavior. Depends on Phases 1 and 2. Completion requires the checks below to pass, with any unavailable live verification recorded as pending.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-007 | Run TEST-001 through TEST-003 using temporary fixtures or a disposable checkout; never modify an operator's `.env` or existing server files. Record the results in this plan. | No | Pending |
| TASK-008 | Run TEST-004 in a disposable server instance with an available UDP port and valid PUBLIC_IP/OWNER_NAME. Record results and any environment limitations. Run `git diff --check` and review the final diff for unrelated edits. | No | Pending |

## 3. Alternatives

- **ALT-001**: Name the variable `PORT` as Valheim does. Prefer `GAME_PORT` because it explicitly describes its purpose and matches the reviewed Abiotic Factor and Satisfactory examples.
- **ALT-002**: Change only the host side of Docker's mapping while retaining the internal port at 8777. This would not implement configurable game-listener behavior.
- **ALT-003**: Copy the peer projects' fixed Compose mappings. This would require additional Compose edits after changing `.env`, so it does not meet REQ-002.
- **ALT-004**: Keep loading `.env.example` in the supplied Compose file. This conflicts with the documented `.env` workflow and can cause the runtime configuration to differ from Compose interpolation.

## 4. Dependencies

- **DEP-001**: Existing Bash and crudini installation for applying settings; no additional runtime package is required.
- **DEP-002**: Docker Compose v2 for resolving and inspecting configuration. Bash and crudini are required for temporary INI checks; a compatible Linux container can supply them on Windows.
- **DEP-003**: Actual game verification requires the server installation, Wine, valid required settings, and an available UDP port. Configuration checks can run without starting the game.

## 5. Files

- **FILE-001**: `scripts/functions.sh` — read GAME_PORT with fallback inside build_settings().
- **FILE-002**: `.env.example` — expose GAME_PORT=8777.
- **FILE-003**: `docker-compose.yml` — read .env, interpolate both published port values, and explicitly pass the effective GAME_PORT.
- **FILE-004**: `README.md` — variable reference, matching Compose example, custom-port usage, recreation, and forwarding instructions.
- **FILE-005**: `plan/feature-game-port-1.md` — record implementation and verification status.

## 6. Testing

Use temporary checks; no new test framework or committed test suite is required for this small configuration change.

Verification recorded 2027-01-01: Git Bash syntax checks passed for both shell scripts. With `crud_wrapper` replaced by a capture function, `build_settings` selected 8777 for unset, empty, and explicit 8777, then 9000 and 9001 for those custom values. This does not verify INI writes. The README and Compose port, env_file, and environment lines match. `git diff --check` passed. Git Bash required execution outside the sandbox because it failed to initialize inside it. Docker and crudini are unavailable; the INI fixture, Compose resolution, and live server/client checks below remain pending. WSL access was denied in the sandbox.

Subsequent verification: Docker Compose v5.8.1 resolved unset, empty, and 8777 to matching 8777/udp ports and container environment; 9000 resolved to 9000/udp, and a shell override of 9001 took precedence over `.env` value 9000 in all three places. A disposable Debian container with crudini verified the same values in Engine.ini, including updating 9000 to 9001 in the same fixture. The Windows checkout had CRLF line endings; the test normalized its temporary copy before sourcing it. A local image build from this checkout may require LF line endings for shell scripts. Live server and client connectivity and execution of the documented docker run examples remain pending.

- **TEST-001**: Run `bash -n scripts/functions.sh scripts/init.sh`. In isolated Bash processes, source functions.sh and run build_settings() against a temporary SERVER_DIR containing the WindowsServer configuration directory, with dummy PUBLIC_IP and OWNER_NAME. Test GAME_PORT unset, empty, 8777, and 9000; read back `[URL] Port` with crudini and require 8777, 8777, 8777, and 9000 respectively. Apply 9000 then 9001 to the same fixture and verify only the latest value remains. Clean up only temporary fixtures.
- **TEST-002**: In a disposable project copy, create a minimal `.env` with dummy required settings. With the shell GAME_PORT cleared, run `docker compose config --format json` for absent, empty, 8777, and 9000 values in `.env`. Require matching environment GAME_PORT, UDP target, and published port in each case, defaulting to 8777. Inspect only these fields to avoid printing unrelated environment secrets.
- **TEST-003**: Repeat Compose resolution with `.env` GAME_PORT=9000 and shell GAME_PORT=9001. Require the environment GAME_PORT and both published-port values to be 9001. Verify the README's Compose example resolves to the same port configuration as the supplied Compose file.
- **TEST-004**: Build and start a disposable instance with GAME_PORT=9000, inspect the published UDP mapping and generated Engine.ini, and verify a game client can connect using the selected port. Change to an available second port, recreate the container, and verify the INI, publishing, and connection again. Separately verify the default-port docker run example and the custom-port example. Do not claim client connectivity based only on Docker metadata or the INI.

## 7. Risks & Assumptions

- **RISK-001**: Existing users who edited `.env.example` directly must copy their settings to `.env` before using the updated supplied Compose file. Document this migration beside the setup instructions.
- **RISK-002**: Port conflicts or unchanged router/firewall rules can prevent connectivity despite correct configuration. Forward the chosen UDP port and use an available host port during verification.
- **RISK-003**: The current first-install path launches AstroServer.exe before build_settings() to generate configuration files. This plan controls the normal configured server launch; changing installation-time generation is outside scope.
- **ASSUMPTION-001**: One GAME_PORT controls both the game listener and the same-numbered host publication in the standard Compose workflow. Independent host/container ports are not required.
- **ASSUMPTION-002**: The operator follows the existing README instruction to create `.env`. No requirement exists to run the updated Compose file without that file.
- **ASSUMPTION-003**: This request authorizes research and planning only. Feature implementation is a subsequent task.

## 8. Related Specifications / Further Reading

- [Indifferent Broccoli repositories](https://github.com/orgs/indifferentbroccoli/repositories)
- [Abiotic Factor .env.example: GAME_PORT naming](https://github.com/indifferentbroccoli/abiotic-factor-server-docker/blob/main/.env.example)
- [Satisfactory .env.example: GAME_PORT naming](https://github.com/indifferentbroccoli/satisfactory-server-docker/blob/main/.env.example)
- [Satisfactory Compose: fixed mappings and example env file](https://github.com/indifferentbroccoli/satisfactory-server-docker/blob/main/docker-compose.yml)
- [Valheim .env.example: PORT naming](https://github.com/indifferentbroccoli/valheim-server-docker/blob/main/.env.example)
- [Valheim startup: passing PORT to the game](https://github.com/indifferentbroccoli/valheim-server-docker/blob/main/scripts/start.sh)
- [Docker Compose interpolation, defaults, and precedence](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)
