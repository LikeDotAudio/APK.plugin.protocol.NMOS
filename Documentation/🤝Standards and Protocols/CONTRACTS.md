# PLUGIN.NMOS contracts

← [Standards and Protocols](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

Every contract that this code keeps. Paths are under `SRC/`.

## MQTT topics

`APK.audio/System/Protocols/nmos/Device/{host}_{port}/{field}`, QoS 0, not retained, restated every `restate_s` (30 s).

The fields (13): `service`, `role`, `api_versions`, `api_proto`, `api_auth`, `priority`, `host`, `port`, `addresses`, `mac`, `vendor`, `last_online`, `online_since`. No field is empty. A test holds the builder to this set (`src/lib.rs`, `the_row_is_exactly_the_published_leaves`).

`api_auth` is `required`, `NONE` or `?` (`src/lib.rs:189`).

## AMWA NMOS discovery

| Service type | Role | Kept by |
|---|---|---|
| `_nmos-node._tcp` | Node API | `src/lib.rs:64` |
| `_nmos-query._tcp` | Query API | `src/lib.rs:64` |
| `_nmos-register._tcp`, `_nmos-registration._tcp` | Registration API | `src/lib.rs:64` |
| `_nmos-system._tcp` | System API (IS-09) | `src/lib.rs:64` |

The plugin status is `discovery-only` (`src/lib.rs:58`).

## Unicast DNS-SD library (exported)

`apkaudio_nmos::unicast`: `Resolver` (UDP, TCP when the answer is truncated), `browse`, `browse_host_domains`, `select_registry`, `query_api_url`. Selection follows BCP-002-01: lowest `pri`, then SRV priority, then name; `pri >= 100` is never chosen (`src/unicast.rs:112`). The receive buffer is 4096 bytes. An explicit Query API URL always wins over discovery (`src/unicast.rs`, header). The caller is PLUGIN.NMOS_CONTROL.

## Command line

`unicast_discover [<resolver-host:port> <domain>]` (example program).

## Configuration keys (`config.ini`, `[nmos]`)

`raise` = `on-sighting`, `enabled`, `restate_s` = 30, `presence_protocols` = `nmos`, `presence_inactive_after_s` = 0.

## Shared runner contracts

The binary is built on `apk-plugin-runner` (the `APK.plugin.SDK` repository). The runner keeps these contracts for this module. File paths are those of the monorepo engine tree.

| Contract | Value | Kept by |
|---|---|---|
| Broker | `MQTT_HOST`, `MQTT_PORT`, `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:363` (usage text), `Docker/plugin-base.yml` |
| Config, retained | `APK.audio/System/Protocols/nmos/config` (the compiled-in `config.ini` as JSON), `/status` = `online`, `/host` on a broker the bench owns | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:181` |
| Last will, retained | `APK.audio/System/Protocols/nmos/incoming/state` = `unavailable` | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:36` |
| Tick | `APK.audio/System/Protocols/nmos/incoming/telemetry`: `uptime_s`, `pid`, `last_tick_age_s`, `image_rev`, `counters` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:409` |
| API description | `APK.audio/System/Protocols/nmos/incoming/api` (retained); asked again on `APK.audio/System/Protocols/nmos/outgoing/api_get` | `DISCOVERY.Engine/SRC/RUNNER/src/api.rs:262`, `wire.rs:152` |
| Self test | `APK.audio/System/Protocols/nmos/outgoing/selftest` and `/outgoing/selftest_run`; the result comes back in the `incoming/` family | `DISCOVERY.Engine/SRC/RUNNER/src/wire.rs:159`, `wire.rs:337` |
| Override | `APK_PLUGIN_CONFIG` = a `config.ini` file that replaces the compiled-in one | `DISCOVERY.Engine/SRC/RUNNER/src/group.rs:34` |
| Watchdog | `APK_PLUGIN_STALL_SECS` (default 120), `APK_PLUGIN_DRAIN_SECS` (default 8), `APK_POD` | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:369` |
| Command line | no arguments runs; `--help`, `--version` print and exit; anything else exits 2 | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:355` |
| Disable | `enabled = false` in the module section: the process idles and reports `stub`, "disabled in config" | `DISCOVERY.Engine/SRC/RUNNER/src/lib.rs:446` |
| Health check | `apk-plugin-health` reads the file the tick writes | `DISCOVERY.Engine/Docker/plugin-base.yml` |
| Loopback telemetry | `GET /status` and `GET /telemetry` on `127.0.0.1:8206`; `APK_TELEMETRY_PORT` moves it, `0` turns it off | `SRC` `agent.toml` `[telemetry]`, `DISCOVERY.Engine/SRC/RUNNER/src/loopback.rs:53` |
| Presence, retained | `APK.audio/Discovery/nmos/{deviceId}`, plus a `presence_topic` leaf beside each device | `DISCOVERY.Engine/SRC/RUNNER/src/presence/mod.rs:4` |
| Device panels, retained | `APK.audio/System/Gui/Panels/<key>`, built from `gui/manifest.json` and its template | `DISCOVERY.Engine/SRC/RUNNER/src/panels.rs:92` |

## Addition: agent state when discovery cannot run

| Contract | Direction | Retained | Detail | Kept at |
|---|---|---|---|---|
| `AgentReport::unavailable` (module `nmos`) | publish | no (QoS 0, restated) | said when `config.ini` is refused or the mDNS daemon does not start; the agent stays up and retries | `SRC/src/lib.rs:139-148`, `:328-344` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/nmos/Device/nmos-cpp_local_3210` | `SRC/src/lib.rs:586` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/nmos/Device/<id>[/<field>]` |
| `APK.audio/System/Protocols/nmos/Device/nmos-cpp_local_3212` | `SRC/src/lib.rs:671` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/nmos/Device/<id>[/<field>]` |

## Additions from the line-by-line audit

Paths follow the convention at the top of this page.

### Discovery, presence and labels

| Contract | Detail | Kept at |
|---|---|---|
| Presence | class `Media Node` | `src/lib.rs:503-505` |
| Exports | `run_browse_agent`, `unicast`, `auth_label`, `summarise_versions`, `version_key` | `src/lib.rs` |
| Unicast DNS | port 53, timeout 2 s, resolvers from `/etc/resolv.conf`; record types A, CNAME, PTR, TXT, AAAA, SRV | `src/unicast.rs:75-85` |
| Panel | models in `gui/manifest.json`, template `gui/nmos/nmos.json` | `gui/manifest.json` |
| Compose label | profile `discovery`. The label `audio.apk.endpoint.1` names `http://127.0.0.1:3212/x-nmos/node/v1.3/self`; no code in this repository opens that port | `Docker/docker-compose.yml:39` |

## Audit coverage

**Read line by line** (11 files): `.gitignore`, `Docker/docker-compose.yml`, `SRC/Cargo.toml`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/examples/unicast_discover.rs`, `SRC/gui/manifest.json`, `SRC/src/bin/apk-nmos.rs`, `SRC/src/lib.rs`, `SRC/src/self_test.rs`, `SRC/src/unicast.rs`.

Limit of that reading: blank lines, comment-only `//` lines, lines that hold only a closing bracket, and inline `#[cfg(test)]` modules were left out. A line was cut at 300 characters.

**Scanned by script only** for widget types and topics: `SRC/gui/nmos/nmos.json`.

**Not read:** `.github/workflows/ci.yml`, `SRC/src/unicast_tests.rs`.

*Part of APK.audio. MIT Licence.*
