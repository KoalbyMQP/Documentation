---
title: Cortex API Reference
sidebar_label: Cortex API Reference
sidebar_position: 2
---

# Cortex API Reference

Cortex is the on-device HTTP control plane for ZaraOS. This page lists the endpoints it exposes.

### Health

#### `GET /health`
Returns server health status. No authentication required.

**Response `200`:**
```json
{ "status": "ok" }
```

---

### Authentication

#### `POST /auth/pair/start`
Start pairing a client. Cortex prints a 6-digit code to the server terminal and never returns it in the response. The code expires after 120 seconds. Starting a new pairing replaces any code that is still pending. **Public.**

**Response `200`:**
```json
{ "expires_in": 120 }
```

---

#### `POST /auth/pair/complete`
Finish pairing by sending the 6-digit code. The response contains a salt, which the client uses to derive its signing token. **Public.**

**Request:**
```json
{ "code": "123456", "label": "my-client" }
```

`label` is optional and defaults to `"Web Client"`.

**Response `200`:**
```json
{ "salt": "<hex>", "label": "my-client", "created_at": "<RFC3339>" }
```

**Response `400`:** `code` is missing.
**Response `401`:** The code is wrong or expired, or no pairing is pending.

---

#### `GET /auth/sessions`
List all paired sessions. `token_prefix` is the first 6 hex characters of the session's token, so it's safe to display. Sessions are kept in memory and are lost when Cortex restarts.

**Response `200`:**
```json
{
  "sessions": [
    { "token_prefix": "a1b2c3", "label": "my-client", "created_at": "<RFC3339>", "last_seen": "<RFC3339>" }
  ]
}
```

---

#### `POST /auth/revoke`
Revoke a session by its token prefix.

**Request:**
```json
{ "token_prefix": "a1b2c3" }
```

**Response `200`:**
```json
{ "revoked": true }
```

**Response `400`:** `token_prefix` is missing.
**Response `404`:** No session has that prefix.

---

### Identity

#### `GET /identity`
Get device identification information. Cortex doesn't read real hardware yet. Every field is a default set when Cortex starts, so the response always matches the example below. Only `location` can be changed (with `PUT /identity/location`), and it goes back to the default when Cortex restarts.

**Response `200`:**
```json
{
  "name": "robot-01",
  "serial": "RPi4-ABC123",
  "location": "warehouse-floor-3",
  "firmware_version": "0.4.2"
}
```

---

#### `PUT /identity/location`
Update the device's location.

**Request:**
```json
{ "location": "warehouse-floor-5" }
```

**Response `200`:**
```json
{ "location": "warehouse-floor-5" }
```

**Response `400`:** location missing or empty

---

#### `GET /ssh`
Get SSH connection details for the device. Cortex doesn't read the network configuration yet. `host`, `port`, `user`, and `hint` are hard-coded. Only `name` comes from the device identity.

**Response `200`:**
```json
{
  "host": "192.168.1.42",
  "port": 22,
  "user": "robot",
  "hint": "ssh robot@192.168.1.42",
  "name": "robot-01"
}
```

---

### Apps

Cortex builds its list of apps from GitHub releases. It reads the releases of each repository listed in `GITHUB_REPOS` and skips drafts. To get an app's name, it takes the release title, removes the version tag, lowercases the rest, and turns spaces and underscores into hyphens. For example, `Python Example v0.0.1` becomes `python-example`.

Release data is cached for 5 minutes, which you can change with `REGISTRY_CACHE_TTL`. If GitHub can't be reached, Cortex keeps serving the last list it cached.

#### `GET /apps`
List all available apps from the registry. `latest_version` is the most recently published release. It's `""` if the app has no releases.

**Response `200`:**
```json
{
  "apps": [
    { "name": "ros2-nav", "repo": "Core", "latest_version": "v1.2.3" }
  ]
}
```

---

#### `GET /apps/{name}/versions`
Get version history for a specific app. Versions are sorted by publish date, newest first. `changelog` is the body text of the release.

**Response `200`:**
```json
{
  "app": "ros2-nav",
  "versions": [
    { "version": "v1.2.3", "published_at": "<RFC3339>", "changelog": "Bug fixes" }
  ]
}
```

**Response `404`:** App not found.

---

### Images (Local Registry)

Endpoints for inspecting and managing container images stored locally on the device. The data comes straight from the container CLI (`docker` if it's installed, otherwise `nerdctl`). It shows what has been pulled or built on the device, not what is available upstream.

> Repository names contain slashes (e.g. `docker.io/koalbymqp/ros2-nav`). In URL path segments, **replace slashes with underscores**: `docker.io_koalbymqp_ros2-nav`. Cortex turns **every** underscore back into a slash, so these endpoints can't reach a repository whose name contains an underscore.

#### `GET /images`
List all locally available container images, grouped by repository. Untagged (`<none>`) images are left out.

**Response `200`:**
```json
{
  "images": [
    {
      "repository": "docker.io/koalbymqp/ros2-nav",
      "tags": ["v1.2.3", "latest"],
      "id": "sha256:abc123...",
      "size": "142.5 MiB",
      "created_at": "2025-06-15 09:30:00 +0000 UTC"
    }
  ]
}
```

**Response `500`:** The container CLI failed.

---

#### `GET /images/{name}/tags`
List all tags for a specific image repository. Use underscores in place of slashes in `{name}`.

**Example:** `GET /images/docker.io_koalbymqp_ros2-nav/tags`

**Response `200`:**
```json
{
  "repository": "docker.io/koalbymqp/ros2-nav",
  "tags": ["v1.2.3", "v1.2.2", "latest"]
}
```

**Response `404`:** No tags found for the image.
**Response `500`:** The container CLI failed.

---

#### `DELETE /images/{name}`
Remove a local image. Use underscores in place of slashes in `{name}`.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `tag` | — | Remove only this tag (e.g. `?tag=v1.2.2`). Omit to remove all tags. |
| `force` | `false` | Force removal even if containers reference the image (`?force=true`). |

**Example:** `DELETE /images/docker.io_koalbymqp_ros2-nav?tag=v1.2.2`

**Response `200`:**
```json
{
  "deleted": "docker.io/koalbymqp/ros2-nav:v1.2.2",
  "detail": "Untagged: docker.io/koalbymqp/ros2-nav:v1.2.2"
}
```

**Response `404`:** Image not found.
**Response `409`:** Removal failed for any reason other than a missing image. Usually this means a container is using the image (use `?force=true` to override).

---

### Instances

An instance is one run of an app's container. Its ID is `<app>-<version>-<unix seconds>`, and the container has the same name. An instance's state is one of `starting`, `running`, `stopping`, `stopped`, or `crashed`.

Every 10 seconds, Cortex checks each `running` instance against the container runtime. If the container has exited, Cortex marks the instance `stopped`. If the container no longer exists, it marks the instance `crashed`.

#### `GET /instances`
List every instance this Cortex process knows about, including stopped ones.

**Response `200`:**
```json
{
  "instances": [
    {
      "id": "ros2-nav-v1.2.3-1700000000",
      "app": "ros2-nav",
      "version": "v1.2.3",
      "image": "docker.io/koalbymqp/ros2-nav:v1.2.3",
      "state": "running",
      "error": "",
      "started_at": "<RFC3339>",
      "stopped_at": null
    }
  ]
}
```

---

#### `GET /instances/{id}`
Get detailed information for a specific instance. Includes `container_id`, `exit_code` and `command_port` beyond what the list endpoint returns. `exit_code` is `null` while the instance is running.

**Response `200`:** Full instance object.

**Response `404`:** Instance not found.

---

#### `POST /instances`
Start a new container instance.

**Request:**
```json
{
  "app": "ros2-nav",
  "version": "latest",
  "image": "",
  "privileged": false,
  "devices": ["/dev/ttyUSB0"],
  "volumes": ["/data/maps:/maps"],
  "env": { "LOG_LEVEL": "debug" }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `app` | Yes | App name |
| `version` | No | A version from the registry. If you leave it out or set it to `"latest"`, Cortex uses the newest version. |
| `image` | No | A full image reference to run directly. Cortex skips the registry, so `app` doesn't have to be in it, and `version` defaults to `dev`. |
| `privileged` | No | Run the container with `--privileged` |
| `devices` | No | Each entry is passed as `--device` |
| `volumes` | No | Each entry is passed as `-v` |
| `env` | No | Each pair is passed as `-e KEY=VALUE` |

If the app is a package in the requirements manifest, the package's `privileged`, `devices`, `volumes`, and `env` settings are applied first. The request's values are then merged on top of them:

- `devices` and `volumes` are added to the package's lists.
- `env` keys in the request replace the package's values.
- `privileged: true` turns on privileged mode. `false` doesn't turn it off.

Cortex also passes `ZARA_INSTANCE_ID`, `ZARA_COMMAND_TRANSPORT` and (if a port was allocated) `ZARA_COMMAND_PORT` to every container. These are added last, so they override any `env` keys with the same names. See [App Interactivity](./interactivity/index.md#environment-cortex-passes-to-every-app).

**Response `201`:** Instance summary. Cortex starts the container with the container CLI before it responds, so the response shows the final state: `"running"` on success or `"crashed"` on failure. A container that fails to start still returns `201`, so check `state` and `error`.

**Response `400`:** Missing `app` field.
**Response `404`:** App or version not found (only when `image` isn't set).
**Response `409`:** An instance of this app is already `starting` or `running`.

---

#### `DELETE /instances/{id}`
Stop a running container instance. Cortex stops the container and then removes it.

**Response `200`:**
```json
{ "id": "ros2-nav-v1.2.3-1700000000", "state": "stopped" }
```

**Response `404`:** Instance not found.

---

#### `POST /instances/{id}/restart`
Restart an instance. Cortex stops the old instance and starts a new one with the same image and version. The new instance has a new ID, so use `new_id` for later requests.

The new container gets the package's run options from the requirements manifest. Options passed in the original `POST /instances` request (`privileged`, `devices`, `volumes`, `env`) are not reused.

**Response `201`:** Cortex starts the new container before it responds, so `state` is `"running"` on success or `"crashed"` on failure.
```json
{
  "old_id": "ros2-nav-v1.2.3-1700000000",
  "new_id": "ros2-nav-v1.2.3-1700000300",
  "app": "ros2-nav",
  "version": "v1.2.3",
  "state": "running",
  "started_at": "<RFC3339>"
}
```

**Response `404`:** Instance not found.

---

#### `POST /instances/{id}/update`
Update an instance to the latest version in the registry. Cortex stops the old instance and starts a new one, which has a new ID. Like restart, the new container uses the package's run options from the requirements manifest, not options passed in the original `POST /instances` request.

**Response `201`:** The instance was updated. `state` is `"running"` on success or `"crashed"` on failure.
```json
{
  "old_id": "ros2-nav-v1.2.2-1700000000",
  "old_version": "v1.2.2",
  "new_id": "ros2-nav-v1.2.3-1700000300",
  "new_version": "v1.2.3",
  "state": "running",
  "started_at": "<RFC3339>"
}
```

**Response `200`:** The instance is already on the latest version. Nothing changes.
```json
{ "message": "already running latest version v1.2.3" }
```

**Response `404`:** Instance not found, or the app has no versions in the registry.

---

#### `GET /instances/{id}/logs`
Fetch container logs. Supports one-shot and streaming modes.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `tail` | `100` | Number of log lines to return. Still applies when `since` is set. |
| `stream` | `false` | Set to `true` for Server-Sent Events streaming |
| `since` | — | RFC3339 timestamp; only return logs after this time |

**Response `200` (non-streaming):** Plain text log output.

**Response `200` (streaming):** SSE stream with structured events. Stays open until the client disconnects or the container exits.

**SSE Event Types:**

**`log`** — a container log line:
```
id: 42
event: log
data: {"ts":"2026-04-12T14:30:05.123Z","seq":42,"stream":"stdout","content":"Navigation started"}
```
| Field | Type | Description |
|-------|------|-------------|
| `ts` | string (RFC3339Nano) | Timestamp from the container runtime |
| `seq` | int | Sequence number. Starts at 1 and counts up on each connection. |
| `stream` | string | `"stdout"` or `"stderr"` |
| `content` | string | The log line text |

**`heartbeat`** — keep-alive sent every 15 seconds:
```
event: heartbeat
data: {"ts":"2026-04-12T14:30:15.000Z"}
```

**`error`** — always the last event. Sent when the stream ends or when the log process can't be started:
```
event: error
data: {"ts":"2026-04-12T14:30:20.000Z","message":"stream ended"}
```

**Reconnection:** Store the `ts` from the last received `log` event. On reconnect, pass `?since=<ts>&stream=true` to resume from where you left off.

**Response `404`:** Instance not found.
**Response `500`:** Fetching the logs failed (non-streaming only).

---

#### `GET /instances/{id}/health`
Health check for a specific instance. Asks the container CLI whether the instance's container is running.

**Response `200`:** Always returned for an instance that exists, so check `healthy` for the result.
```json
{
  "id": "ros2-nav-v1.2.3-1700000000",
  "healthy": true,
  "last_checked": "<RFC3339>",
  "output": "OK"
}
```

When `healthy` is `false`, `output` gives the reason. It's the container CLI's error if the check failed, or otherwise a message like `instance is stopped`.

**Response `404`:** Instance not found.

---

#### `GET /instances/{id}/metrics`
Get CPU, memory, and uptime metrics for an instance, read with the container CLI's `stats` command.

**Response `200`:**
```json
{
  "id": "ros2-nav-v1.2.3-1700000000",
  "cpu_percent": 0.42,
  "memory_mb": 84.5,
  "uptime_seconds": 3600
}
```

`uptime_seconds` is `0` once the instance has stopped. If the `stats` command fails, the response is still `200`, but it has an `error` field in place of `cpu_percent` and `memory_mb`:
```json
{ "id": "ros2-nav-v1.2.3-1700000000", "uptime_seconds": 0, "error": "<CLI error>" }
```

**Response `404`:** Instance not found.

---

### Interactivity

These endpoints let the Driver Station send commands to a running app, adjust its controls, and stream its telemetry. See [App Interactivity](./interactivity/index.md) for how they work and [Writing Interactive Apps](./interactivity/writing-interactive-apps.md) for the app side.

Shared behavior for every endpoint in this section:

- `{id}` is an instance ID **or an app name**. An app name resolves to the app's current instance (the newest `starting` or `running` one, else the newest of any state), so a Driver Station that addresses the app by name keeps working after a restart or update. The resolved instance ID is returned in the `X-Zara-Instance` response header. Cortex lists this header in `Access-Control-Expose-Headers`, so a browser-based Driver Station can read it.
- The instance must be `running`.
- Cortex forwards the request over the command transport set by `CORTEX_COMMAND_TRANSPORT` (`http` by default, or `ros`), and names it in the `transport` field of the response.
- Command, discovery and control requests time out after 5 seconds.

Common error responses:

| Status | Meaning |
|--------|---------|
| `400` | Invalid JSON, bad command or control name, or bad args (from the app) |
| `404` | Instance not found, or the app has no such command or control |
| `409` | Instance isn't running. The body is `{"error": "instance is <state>"}`. |
| `500` | The app's handler raised an exception |
| `502` | Cortex couldn't reach the app's command server, or (for `/commands` and `/controls` only) the app's reply wasn't valid JSON in the SDK's reply shape |
| `503` | (`ros` only) The bridge couldn't find the app's ROS service within 2 seconds |
| `504` | The app didn't reply in time (5 seconds for Cortex, 4 seconds for the `ros` bridge) |

---

#### `POST /instances/{id}/command`
Run a command in the app.

**Request:**
```json
{ "command": "add", "args": { "n": 3 } }
```

| Field | Required | Description |
|-------|----------|-------------|
| `command` | Yes | Command name. Must match `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$`. Names starting with `_` are reserved for SDK built-ins and are rejected. |
| `args` | No | JSON object bound to the handler's parameters by name. Defaults to `{}`. |

**Response:** The HTTP status is the one the app reported (`200`, `400`, `404` or `500`). Under `ros` it can also be `503` or `504` from the bridge.
```json
{
  "instance": "interactive-counter-dev-1731280000",
  "command": "add",
  "transport": "http",
  "forward_us": 412,
  "reply": { "ok": true, "result": 45, "error": null, "handler_us": 6 }
}
```

| Field | Description |
|-------|-------------|
| `forward_us` | Time Cortex spent delivering the command and waiting for the reply, in microseconds |
| `reply.ok` | Whether the handler succeeded |
| `reply.result` | The handler's return value |
| `reply.error` | Error message, or `null` |
| `reply.handler_us` | Time the handler itself ran, in microseconds |

Cortex doesn't validate the reply. If the app's reply isn't valid JSON, `reply` is the raw body as a string, returned with whatever status the app sent.

If Cortex itself can't reach the app (`502`) or times out (`504`), there's no `reply`. The body has an `error` field instead:
```json
{
  "instance": "interactive-counter-dev-1731280000",
  "command": "add",
  "transport": "http",
  "forward_us": 5000812,
  "error": "could not reach instance command server: context deadline exceeded"
}
```

Under `ros`, the bridge answers Cortex even when the app doesn't. A `503` (no ROS service found) or a `504` (the app didn't reply within the bridge's 4-second timeout) therefore has a `reply` with `ok: false`, not a top-level `error`:
```json
{
  "instance": "interactive-counter-dev-1731280000",
  "command": "add",
  "transport": "ros",
  "forward_us": 2004113,
  "reply": {
    "ok": false,
    "result": null,
    "error": "no command service for instance interactive-counter-dev-1731280000 (/zara/i_interactive_counter_dev_1731280000/command)",
    "handler_us": 0
  }
}
```

---

#### `GET /instances/{id}/commands`
List the commands the app accepts and their parameters, so the Driver Station can build controls for them.

**Response `200`:**
```json
{
  "instance": "interactive-counter-dev-1731280000",
  "transport": "http",
  "commands": [
    {
      "name": "set_rate",
      "params": [ { "name": "hz", "required": true, "type": "float" } ],
      "doc": "How many times per second the counter ticks (0.1 - 100)."
    },
    {
      "name": "add",
      "params": [ { "name": "n", "required": false, "type": "int", "default": 1 } ],
      "doc": "Add n to the counter immediately."
    }
  ]
}
```

Each parameter has `type` only if the handler annotates it, and `default` only if it has a default. `doc` is the handler's docstring, or `null`.

If the app's SDK predates discovery, the error is `app does not support command discovery (SDK too old?)`.

---

#### `GET /instances/{id}/controls`
List the app's controls (sliders and toggles) with their current values.

**Response `200`:**
```json
{
  "instance": "demo-dev-1731280000",
  "transport": "http",
  "controls": [
    {
      "name": "speed",
      "type": "float",
      "min": 0,
      "max": 100,
      "step": 1,
      "default": 50,
      "value": 72.5,
      "doc": "Motor speed in percent.",
      "handler_calls": 14,
      "last_seq": 213
    }
  ]
}
```

| Field | Description |
|-------|-------------|
| `type` | `float`, `int`, `bool`, `str`, or `null` if the handler has no annotation |
| `min`, `max`, `step` | Slider range and step, or `null` |
| `value` | The last value the app's handler finished applying, or `null` if it hasn't applied one yet |
| `handler_calls` | How many times the handler has run |
| `last_seq` | The `seq` of the newest accepted update, or `null` |

---

#### `PUT /instances/{id}/controls/{name}`
Set a control's value. Cortex returns as soon as the app has accepted the value, without waiting for the app's handler to run.

**Request:**
```json
{ "value": 42, "seq": 17 }
```

| Field | Required | Description |
|-------|----------|-------------|
| `value` | Yes | The new value. The app converts it to the control's type and checks it against `min` and `max`. |
| `seq` | No (recommended) | An integer the Driver Station increments on every update of this control. Updates with a `seq` that isn't newer than the last accepted one are dropped. |

The app only ever applies the newest value. If updates arrive faster than its handler runs, the intermediate values are skipped. After the handler applies a value, the app publishes it as telemetry `controls.<name>`.

**Response `200`:**
```json
{
  "instance": "demo-dev-1731280000",
  "control": "speed",
  "accepted": true,
  "stale": false,
  "value": 42,
  "forward_us": 380
}
```

If the update was stale, `accepted` is `false`, `stale` is `true`, and `value` is the newer value the app already has. This still returns `200`.

**Response `400`:** Missing `value`, a non-integer `seq`, a value of the wrong type, or a value outside `min`/`max`.
**Response `404`:** No control with that name.

---

#### `GET /instances/{id}/telemetry`
Stream the values the app publishes with `zc.publish`, as Server-Sent Events. Cortex proxies the app's own loopback stream, so the Driver Station only ever talks to Cortex, behind Cortex auth.

**Query parameters:**

| Parameter | Description |
|-----------|-------------|
| `max_hz` | Cap on how many batches per second this viewer receives, from `0` to `1000`. `0` or leaving it out means no cap. |

**Events:**

```
event: snapshot
data: {"ts": 1731280000123, "values": {"count": 41, "rate_hz": 1.0}}

event: telemetry
data: {"ts": 1731280000456, "values": {"count": 42}}

event: telemetry
data: {"ts": 1731280000789, "values": {"controls.speed": 42}}
```

| Event | When |
|-------|------|
| `snapshot` | Once, on connect: the latest value of every key |
| `telemetry` | Whenever keys change: only the changed keys |
| `error` | The app closed its stream, for example because it stopped or crashed. `data` is `{"message": "instance telemetry stream ended"}`, and the stream ends. |

`ts` is a unix timestamp in milliseconds. Values are "latest wins" per key: a slow viewer skips intermediate values rather than falling behind. While nothing is published, the app sends a `: keepalive` comment line every 15 seconds.

**Response `400`:** `max_hz` isn't a number from 0 to 1000.
**Response `404`:** Instance not found, or the app's SDK doesn't support telemetry.
**Response `501`:** The active transport (`ros`) doesn't support telemetry.

---

### Diagnostics

> Diagnostic tests currently return seeded/mock results — not yet running real hardware checks. Every test returns the same result each time: `camera-check` always fails and the other three always pass.

#### `GET /diagnostics`
Run all diagnostic tests and return aggregated results. Even though this is a `GET`, it changes state: it saves each test's result (see `GET /diagnostics/{test}`) and adds a `diagnostic_run` event to the event log.

**Response `200`:**
```json
{
  "ran_at": "<RFC3339>",
  "passed": 3,
  "failed": 1,
  "results": [
    { "name": "lidar-ping", "passed": true, "output": "LIDAR responding at 10Hz", "duration_ms": 320, "ran_at": "<RFC3339>" },
    { "name": "camera-check", "passed": false, "output": "No device found at /dev/video0", "duration_ms": 50, "ran_at": "<RFC3339>" }
  ]
}
```

**Built-in tests:**
| Test | Description | `duration_ms` | Mock result |
|------|-------------|---------------|-------------|
| `lidar-ping` | LIDAR sensor responsiveness | `320` | Pass |
| `camera-check` | Camera device detection | `50` | Fail |
| `network-reachability` | Gateway connectivity | `80` | Pass |
| `disk-space` | Disk usage check | `10` | Pass |

The durations are fixed values, not measured times.

---

#### `GET /diagnostics/history`
Get historical diagnostic run summaries. Currently returns generated mock data (max 5 entries) — not yet persisting real run history.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `limit` | `20` | Max number of history entries (capped at 5 with mock data) |

**Response `200`:**
```json
{
  "history": [
    { "ran_at": "<RFC3339>", "passed": 4, "failed": 0 }
  ]
}
```

---

#### `GET /diagnostics/{test}`
Get the last result for a specific diagnostic test without running it again. If the test hasn't been run since Cortex started, this returns a seeded result whose `ran_at` is 5 minutes before startup.

**Response `200`:**
```json
{ "name": "lidar-ping", "passed": true, "output": "LIDAR responding at 10Hz", "duration_ms": 320, "ran_at": "<RFC3339>" }
```

**Response `404`:** Test not found.

---

#### `POST /diagnostics/{test}/run`
Run a specific diagnostic test on demand and save its result. Unlike `GET /diagnostics`, this doesn't add an event to the event log.

**Response `200`:**
```json
{ "name": "lidar-ping", "passed": true, "output": "LIDAR responding at 10Hz", "duration_ms": 320, "ran_at": "<RFC3339>" }
```

**Response `404`:** Test not found.

---

### ROS Integration

> ROS endpoints currently return mock/seeded data. None of them connect to ROS 2 yet. Every response comes from the same fixed example graph, with the nodes `/navigation`, `/lidar_driver`, and `/camera`.

#### `GET /ros/nodes`
List active ROS 2 nodes.

**Response `200`:**
```json
{
  "nodes": [
    { "name": "/navigation", "namespace": "/", "status": "active" }
  ]
}
```

---

#### `GET /ros/topics`
List ROS 2 topics with type and subscriber info.

**Response `200`:**
```json
{
  "topics": [
    { "name": "/cmd_vel", "type": "geometry_msgs/msg/Twist", "publishers": 1, "subscribers": 2 }
  ]
}
```

---

#### `GET /ros/topic/{name}/echo`
Echo recent messages from a ROS topic. Pass the topic name without its leading slash. Cortex adds the slash back, so `GET /ros/topic/cmd_vel/echo` echoes `/cmd_vel`.

Underscores are **not** turned into slashes, and `{name}` can't contain a slash, so this endpoint can't reach nested topics like `/sensors/scan`. In the mock data, `type` is always `geometry_msgs/msg/Twist` and `messages` is always empty, whatever the topic.

**Response `200`:**
```json
{ "topic": "/cmd_vel", "type": "geometry_msgs/msg/Twist", "messages": [] }
```

---

#### `GET /ros/services`
List available ROS 2 services.

**Response `200`:**
```json
{
  "services": [
    { "name": "/navigation/reset", "type": "std_srvs/srv/Trigger" }
  ]
}
```

---

#### `GET /ros/graph`
Get the ROS node-topic graph showing connections between nodes.

**Response `200`:**
```json
{
  "nodes": ["/navigation", "/lidar_driver", "/camera"],
  "edges": [
    { "from": "/lidar_driver", "to": "/navigation", "topic": "/scan" }
  ]
}
```

---

### Events

#### `GET /events`
Query the event log with optional filtering. Events are retained in-memory (last 500) and are cleared when Cortex restarts.

The response holds the **newest** events that match, up to `limit`, sorted oldest to newest.

**Query Parameters:**
| Param | Default | Description |
|-------|---------|-------------|
| `since` | — | RFC3339 timestamp; return only events strictly after this time. An invalid value is ignored instead of rejected. |
| `type` | — | Filter by event type |
| `limit` | `50` | Max events to return. A value that isn't a positive number falls back to `50`. |

**Response `200`:**
```json
{
  "events": [
    { "id": "evt_0001", "type": "instance_started", "timestamp": "<RFC3339>", "data": { "app": "ros2-nav" } }
  ]
}
```

**Event types:**
| Type | Emitted when |
|------|--------------|
| `auth_paired` | A client finishes pairing |
| `auth_revoked` | A session is revoked |
| `instance_started` | An instance is started, restarted, or updated |
| `instance_start_failed` | A container fails to start |
| `instance_stopped` | An instance is stopped |
| `instance_reconciled` | The 10-second background check changes an instance's state |
| `image_deleted` | A local image is removed |
| `diagnostic_run` | `GET /diagnostics` runs all tests (running a single test doesn't emit one) |
| `manifest_updated` | The requirements manifest is replaced |
| `package_discovered` | A package is added to the requirements manifest from an image |
| `package_deleted` | A package is removed from the requirements manifest |
| `requirement_started` | The requirements bootloader starts a package |
| `requirement_start_failed` | The requirements bootloader fails to start a package |
| `requirement_updated` | A package is updated to a newer version through the requirements system |

---

### Shell (WebSocket)

Opening a shell takes two steps: get a ticket with a signed request, then use the ticket to open the WebSocket. Browsers can't add custom headers to a WebSocket handshake, so the ticket takes the place of the signature headers.

#### `POST /shell/ticket`
Issue a one-time ticket for WebSocket shell access. Ticket expires after 30 seconds. It's used up by the first `GET /shell` that presents it, even if that connection then fails, so get a new ticket for every connection.

**Response `200`:**
```json
{ "ticket": "<base64-token>", "expires_in": 30 }
```

---

#### `GET /shell?ticket=<ticket>`
Upgrade to a WebSocket connection for an interactive shell session. **Public** (authenticated via ticket). Spawns `/bin/sh` with a full PTY.

**WebSocket Protocol:**
- **Binary frames (server → client):** PTY output
- **Binary frames (client → server):** Keyboard input (written to PTY)
- **Text frames (client → server):** Control messages only — `{"type": "resize", "cols": 120, "rows": 40}`. Any other text frame is ignored and isn't passed to the shell, so keyboard input must be sent as binary frames.

Connection stays open until the client disconnects or the shell process exits. If the shell can't be started, Cortex sends one text frame with the error and closes the connection.

**Response `401`:** The ticket is missing, unknown, already used, or expired. The body is plain text, not JSON.

---

## Data Models

In these tables, `time` means an RFC3339 timestamp string.

### Instance

Returned by the instance endpoints.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique ID, `<app>-<version>-<unix seconds>` |
| `app` | string | App name |
| `version` | string | Release tag, or `dev` when the instance was started from an `image` override |
| `image` | string | Full container image reference |
| `container_id` | string | Container name, the same as `id`. Only returned by `GET /instances/{id}`. |
| `state` | string | `starting`, `running`, `stopping`, `stopped`, or `crashed` |
| `error` | string | Failure message, or `""` if there is none |
| `started_at` | time | When the instance was created |
| `stopped_at` | time or `null` | When the instance stopped. `null` while it's running. |
| `exit_code` | int or `null` | Exit code. `null` while it's running. Only returned by `GET /instances/{id}`. |
| `command_port` | int | Loopback port the app's command server listens on, passed to the app as `ZARA_COMMAND_PORT`. `0` if none was allocated. Only returned by `GET /instances/{id}`. See [App Interactivity](./interactivity/index.md). |

### Event

Returned by `GET /events`.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Sequential event ID (`evt_0001`, `evt_0002`, …) |
| `type` | string | Event type. See the event types table under `GET /events`. |
| `timestamp` | time | When the event occurred |
| `data` | object | Event details. The fields depend on the event type. |

### DiagResult

Returned by the diagnostics endpoints.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Test name |
| `passed` | bool | Whether the test passed |
| `output` | string | Human-readable output |
| `duration_ms` | int | Execution time in milliseconds |
| `ran_at` | time | When the test was run |

### Identity

Returned by `GET /identity`.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Device name |
| `serial` | string | Hardware serial number |
| `location` | string | Physical location |
| `firmware_version` | string | Current firmware version |

### LocalImage

Returned by `GET /images`.

| Field | Type | Description |
|-------|------|-------------|
| `repository` | string | Image repository name (e.g. `docker.io/koalbymqp/ros2-nav`) |
| `tags` | string[] | All tags present locally |
| `id` | string | Image ID |
| `size` | string | Human-readable image size, as the container CLI reports it |
| `created_at` | string | When the image was created, as the container CLI formats it (not RFC3339) |

### App (Registry)

Returned by `GET /apps`. To get an app's version list, call `GET /apps/{name}/versions`.

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | App name, derived from the release title |
| `repo` | string | GitHub repository the releases come from |
| `latest_version` | string | Most recently published release tag, or `""` if there are no releases |

### Version

Returned in the `versions` list of `GET /apps/{name}/versions`, newest first.

| Field | Type | Description |
|-------|------|-------------|
| `version` | string | Release tag |
| `published_at` | time | When the release was published |
| `changelog` | string | Release notes (the release body) |
