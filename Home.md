# CustomPBX documentation

CustomPBX manages FreeSWITCH configuration and provides an administration UI, an API, and a browser phone. The release binary embeds the web UI. You can connect CustomPBX to an existing FreeSWITCH instance or run it with FreeSWITCH and PostgreSQL in Docker Compose.

| Guide | What it covers |
| --- | --- |
| [Installation and first login](install.md) | Compose, release binary, administrator password, startup checks, and keeping data during upgrades |
| [Configuration and diagnostics](features.md) | Directory, modules, Dialplan, call tracing, dashboards, CDR, logs, and HEP |
| [Set up WebRTC calls](Setup-WebRTC-calls) | Directory user, FreeSWITCH secure signaling, and the built-in phone |
| [Configuration API](Configuration-API) | POST and WebSocket requests, responses, and write timeouts |

Match the instructions to the files and version in your checkout. The installation guide calls out the differences between v0.3.1 and checkouts that include the newer Quick Start.

[Releases](https://github.com/custompbx/custompbx/releases) · [Container images](https://github.com/custompbx/custompbx/pkgs/container/custompbx) · [Older API reference](https://zusrut.github.io/slate/)

![CustomPBX system diagram](https://github.com/custompbx/doc/raw/master/img/Diagram1.png)
