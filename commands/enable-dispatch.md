---
name: enable-dispatch
description: Enable remote HTTP enforcement via robot-md-gateway for this ROBOT.md robot. Never prints bearer tokens or secrets into this conversation.
---

Guide the person at the machine to provision `robot-md-gateway` (Layer 3 enforcement) for this robot. Never run commands that open `/dev/ttyACM*` or print `bearers.yaml` into this conversation.

Preconditions:

1. `ROBOT.md` must exist at the workspace root. If it is missing, stop and tell the user to run `robot-md init` at the machine first.
2. Check that `robot-md` (>= 2.0.1) is installed (`robot-md --version`), or that `robot-md-gateway` is installed (`robot-md-gateway --help`). Do NOT use the deprecated `robot-md-dispatcher` command or package name.

Choose the appropriate setup path for the operator:

### Option A — Production systemd install on the robot (recommended)

Give the person at the machine this command to run themselves (requires `sudo`):

```bash
robot-md install-gateway
```

This creates the `robot-md-gateway` system user, installs `robot-md-gateway` into `/opt/robot-md-gateway/.venv`, generates `/etc/robot-md-gateway/bearers.yaml` (mode `0600`) with an `actuate` token and a `role: supervisor` token, writes `/etc/robot-md-gateway/gateway.env`, and enables `robot-md-gateway.service` on `127.0.0.1:8080`.

### Option B — Local workspace config scaffold (bench/dev)

Run `robot-md-gateway init --yes --no-token-stdout` in the workspace root (only if `robot-md-gateway` is installed).

After setup completes:

1. Tell the user that bearer tokens live in `bearers.yaml` (mode `0600`) and were intentionally not printed here to keep secrets out of this conversation's context.
2. Remind the user to:
   - Add a `tier: commission` entry to `bearers.yaml` by hand (needed to clear/arm the gateway and any latched actuator).
   - Provide the `actuate` token to the MCP server via `ROBOT_MD_GATEWAY_BEARER` (or a dedicated `ROBOT_MD_BEARERS_FILE`).
   - Keep the `role: supervisor` token on the supervising person's device (never on the robot or agent host) and send heartbeats (`robot-md-gateway heartbeat`) before arming with `robot-md-gateway clear`.
   - For Option B, add `bearers.yaml`, `.env`, and `dispatch-test.sh` to `.gitignore`, and start the gateway with:
     ```bash
     robot-md-gateway serve --bearers ./bearers.yaml --robot-md ./ROBOT.md
     ```

Do not read, echo, or repeat the contents of `bearers.yaml`, `gateway.env`, or any bearer token in this conversation under any circumstances.
