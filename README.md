![OS](https://img.shields.io/badge/OpenWrt-blueviolet) ![License](https://img.shields.io/badge/License-MIT-green)
# OpenWrt AI Assistant Application - Oasis

> [!CAUTION]
> This project is experimental software that enables AI-driven control of network devices.
> It is not intended for end-user use at this stage.

> [!NOTE]
> This is the [kozhini/oasis](https://github.com/kozhini/oasis) fork of [utakamo/oasis](https://github.com/utakamo/oasis).
> It tracks upstream `master` and ships prebuilt packages built by GitHub Actions.
> The packages are architecture-independent (Lua/JavaScript only, no kernel modules), so they
> install on any device running OpenWrt 24.x; the only requirements are the user-space
> dependencies from the standard feeds (Lua runtime, `lua-curl-v3`, `luci-compat`, `ucode`).

Oasis connects OpenWrt with an AI model. You chat with the AI, it can inspect the router and,
when tools are enabled, change settings for you - with confirmation and rollback where the
modules provide it.

Supported AI services: OpenAI-compatible endpoints, Ollama, Google Gemini, Anthropic,
OpenRouter, LM Studio.

## Packages

| Package | What it is / why |
| :--- | :--- |
| oasis | Core engine: AI chat, chat storage, rollback, rpcd services (`oasis.chat`, `oasis.title`) and the console client (`oasis`). Required by every other package. |
| luci-app-oasis | LuCI Web UI for Oasis: chat, tools, general settings and rollback pages. Without it Oasis works from the console only. |
| oasis-mod-tool | Gives the AI tools to act on the router (network, system, services, Wi-Fi over ubus), the tool manager and the confirmation forms. Without it the AI can only answer in text. |
| oasis-mod-agent | Agent mode: multi-step tasks where the AI chains several tool calls under policy and round limits. |
| oasis-mod-retired | Archive of deprecated features (e.g. the legacy assist filter and the rollback daemon `oasisd`). Install only if you need the old behaviour. |
| oasis-mod-spring | Automation daemon (`spring`, `springd`) with netlink hooks. Not built by the workflow. |
| oasis-mod-test | Developer test harness and assertion suite. Not meant for a production router. |
| oasis-tool-edge | Tool Edge RPC account management. Not built by the workflow. |
| oasis-tool-maker | Helper for creating your own tool definitions. Not built by the workflow. |
| luci-i18n-oasis-ja | Japanese translation of the Web UI. Not built by the workflow. |

## Install

| Detail | Description |
| :---: | :--- |
| OpenWrt Version Support | 24.x |
| Hardware Support | All (packages are architecture-independent) |
| Install Size | 1.44MiB |

```
wget -O - https://raw.githubusercontent.com/kozhini/oasis/refs/heads/main/oasis_installer.sh | sh
```

> Packages are downloaded from the latest release of this fork.
> To install a specific release: `RELEASE_TAG=build-YYYYMMDD-<sha> wget -O - ... | sh`.

> [!NOTE]
> If an SSL certificate error occurs, check the clock with `date`; if the time is wrong, run
> `/etc/init.d/sysntpd restart` and retry.

## Upgrade

The upgrade script updates Oasis to the latest version and keeps your settings.

```
wget -O - https://raw.githubusercontent.com/kozhini/oasis/refs/heads/main/oasis_upgrade.sh | sh
```

## Build from source (GitHub Actions)

The prebuilt packages are produced by `.github/workflows/build.yaml`:
**Actions → Build Oasis packages → Run workflow.**

Inputs: `immortalwrt_version` (default 24.10.6), `target` (default mediatek), `subtarget`
(default filogic), `arch` (default aarch64_cortex-a53) - set them to match your device.

The workflow downloads the matching ImmortalWrt SDK, builds `oasis`, `luci-app-oasis`,
`oasis-mod-tool`, `oasis-mod-agent` and `oasis-mod-retired` from this repository, uploads
them as an artifact and publishes a release tagged `build-YYYYMMDD-<sha>`.

## Uninstall

```
opkg remove luci-app-oasis
opkg remove oasis-mod-agent
opkg remove oasis-mod-tool
opkg remove oasis
rm -r /etc/oasis
```

## Usage

### Web UI

[Network] → [Oasis]:

- **General Setting** - configure AI services and Function Calling, storage path, rollback.
  Tools are only usable when **Function Calling** is enabled for the selected service.
- **Chat** - chat with the AI; chats can be renamed, exported and deleted. Attach a UCI
  configuration to a message with **Attach UCI info** so the AI sees your current settings.
- **Agent mode** (switch next to the input) - the AI uses tools automatically, including
  enabling or disabling them. Shared by all chats, users and CLI sessions; saved across reboots.
- **Tools** - enable or disable individual tools per server when Agent mode is off.

### CLI

```
root@OpenWrt:~# oasis --help
```

| Command | What it does |
| :--- | :--- |
| `oasis add` | Register an AI service (endpoint, API key, model). |
| `oasis select` | Switch the active AI service. |
| `oasis chat` | Interactive chat (`/exit`, `/history`). |
| `oasis prompt <message>` | Send one prompt and print the reply. |
| `oasis list` / `oasis chat no=<n>` | List saved chats and resume one. |
| `oasis tools` | Enable or disable tools. |

### Reading logs

The `get_logs` tool (server `oasis.system`) returns recent `logread` output, optionally
filtered by a keyword such as a service name (plain substring, not a regex; default 50 lines,
max 100):

```
root@OpenWrt:~# ubus call oasis.system get_logs '{"name":"podkop","lines":"20"}'
```

Ask the AI "read the podkop logs" - it calls the tool and analyses the result. Attaching the
service's UCI configuration via **Attach UCI info** lets it compare logs with the settings.

## RPC (JSON-RPC 2.0)

Oasis can be driven from other devices (e.g. a mobile client) over ubus HTTP. Enable RPC in
General Setting, install `uhttpd-mod-ubus`, then authenticate against `http://<router>/ubus`
and call `oasis.chat` methods (`send`, `load`, `list`, ...). See `ubus -v list oasis` and
`ubus -v list oasis.chat` on the device for the exact methods.

## Dependencies

Oasis: `libcurl4`, `lua`, `lua-curl-v3`, `libubus-lua`, `luci-lua-runtime`, `luci-lib-nixio`,
`luci-lib-ip`, `luci-lib-jsonc`, `luci-lib-base`, `ucode-mod-lua`.
luci-app-oasis: `luci-compat`, `oasis`.

## License

This project is licensed under the MIT License.

### Third-party licenses

This project includes the [Material Icons](https://github.com/google/material-design-icons) font by Google,
licensed under the Apache License, Version 2.0.
