# PLUGIN.NMOS operator manual

← [Manual and Artifacts](INDEX.md) · [Wiki home](../README.md) · [Repo README](../../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

This plugin finds AMWA NMOS APIs on your network. It lists registries, nodes and system APIs that announce themselves with mDNS. It does not register, query or connect. PLUGIN.NMOS_CONTROL does that.

## Before you start

- The broker must run on the node.
- The node and the APIs must be on the same network segment.
- The node must have the `discovery` role.

## Start the plugin

1. Open a terminal in the APK.audio monorepo.
2. Start the container:

```sh
COMPOSE_PROFILES=discovery docker compose -f 'PODS/POD.THICK/PLUGINS/PLUGIN.NMOS/Docker/docker-compose.yml' up -d
```

3. Watch `APK.audio/System/Protocols/nmos/Device/#`.

## Screen description

Each endpoint presents one panel. It shows fields only.

![Shipped NMOS panel template](../%F0%9F%93%B8Shots/panel-api.png)

The picture shows the shipped template with no device. The Touch Panel Builder draws it.

## Operate

1. Read `role` to know the kind of API.
2. Read `api_versions`, `api_proto` and `api_auth`.
3. Read `priority`. A value of 100 or more means that the registry asks clients not to use it.

### Find a registry with DNS

1. Run `cargo run -p apkaudio-nmos --example unicast_discover` in the workspace.
2. Give a resolver and a domain to ask one server, for example `127.0.0.1:5100 testsuite.nmos.tv`.
3. Read the list. The tool exits with an error code when it finds nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No rows | mDNS does not cross a router | Use the unicast tool or a configured registry URL |
| `api_auth` shows `?` | The API did not say | Ask the owner of the API |
| `Agent/state` is `unavailable` | The mDNS daemon did not start | Read the log; the plugin tries again |
| A row goes away | The API said goodbye or its record expired | Check the API |

## Limits

- The plugin reads mDNS only. It never opens an HTTP connection.
- The plugin does not retain the rows. It publishes them again every 30 seconds.

*Part of APK.audio. MIT Licence.*
