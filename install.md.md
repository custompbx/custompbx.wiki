# Installation and first login

Use the Compose files from the same checkout as the application you want to run. If you are starting from source, clone the repository and open its root directory.

```bash
git clone https://github.com/custompbx/custompbx.git
cd custompbx
```

The available files determine which instructions apply.

| Files or environment | Installation path |
| --- | --- |
| Your checkout contains `compose.quickstart.yml` | [Docker Compose Quick Start](#docker-compose-quick-start) |
| Your checkout contains `docker-compose.yml`, including the v0.3.1 release | [Standard Docker Compose](#standard-docker-compose) |
| FreeSWITCH and PostgreSQL are already running | [Install the release binary](#install-the-release-binary) |

## Docker Compose Quick Start

Install Docker with the Compose plugin. From the repository root, run the following command when `compose.quickstart.yml` is present.

```bash
docker compose -f compose.quickstart.yml up --build --wait --wait-timeout 120
```

Compose builds CustomPBX, starts PostgreSQL and FreeSWITCH, and waits for database and ESL connectivity. The stack publishes the web UI on localhost. To change the host port, set `CUSTOMPBX_WEB_PORT` in `.env` beside the Compose file and use that port in the URL. This setup creates a demo CDR table on a fresh database.

Retrieve the generated password for the first `admin` login.

```bash
docker compose -f compose.quickstart.yml exec -T custompbx cat /var/lib/custompbx/initial_admin_password
```

Open [https://127.0.0.1:8080/cweb/](https://127.0.0.1:8080/cweb/). For the local self-signed certificate, use the browser's trust prompt for this installation. Sign in as `admin`, then open the user menu and change the password under **Profile**. CustomPBX removes the initial password file after the first password change. If the database already has an administrator, use the existing password.

## Standard Docker Compose

Run the following from the repository root. Create `docker/config.json` from `docker/config.example.json` on the first installation. Keep your existing file when upgrading.

```bash
test -e docker/config.json || cp docker/config.example.json docker/config.json
```

```powershell
if (-not (Test-Path -LiteralPath 'docker/config.json')) {
    Copy-Item -LiteralPath 'docker/config.example.json' -Destination 'docker/config.json'
}
```

Before starting, set matching database credentials in the Compose PostgreSQL service and `docker/config.json`. Set `freeswitch.esl.pass` to the password used by FreeSWITCH's event socket. For an installation accessible from other hosts, set the web and XML Curl TLS certificates and review the published web, SIP, and RTP ports.

The v0.3.1 Compose file uses `postgres:latest` with a mount at `/var/lib/postgresql/data`. For a fresh installation from that release, set `services.postgres.image` to `postgres:17` to match that layout. For an existing database, retain its running PostgreSQL major version until you can migrate the data. Newer Compose files pin PostgreSQL 18 and mount the parent directory `/var/lib/postgresql`. [PostgreSQL container volume layout](https://hub.docker.com/_/postgres#pgdata)

```bash
docker compose up -d --build
docker compose ps
```

Current builds put the generated first-login password in `/app/initial_admin_password` with the standard Compose file.

```bash
docker compose exec -T custompbx cat /app/initial_admin_password
```

Open [https://127.0.0.1:8080/cweb/](https://127.0.0.1:8080/cweb/), then sign in and change the password under **Profile** as above. For a fresh v0.3.1 database, the legacy first login uses `admin` as both the username and password. Change it in **Profile** before exposing the service. A database with an existing administrator keeps its configured password.

## Check startup and upgrade safely

| Symptom or task | What to check |
| --- | --- |
| A container fails to start | Run `docker compose ps` and `docker compose logs --tail 100 custompbx postgres freeswitch`. Add `-f compose.quickstart.yml` to the Compose command if you started Quick Start. |
| The web UI loads but a dependency is disconnected | On builds with the readiness endpoint, open `/readyz` on the CustomPBX web host and inspect `database` and `esl`. Check the service names, ports, and matching passwords in the configuration. |
| The initial password file is absent | Wait for database initialization and check the path for the Compose file in use. On current builds the file disappears after the first password change. |
| Port 8080 is in use with Quick Start | Set `CUSTOMPBX_WEB_PORT=18080` in `.env` and open `https://127.0.0.1:18080/cweb/` after restarting Quick Start. |
| Replace just the CustomPBX container | Run `docker compose up -d --build --no-deps custompbx` with the same Compose file as the running project. |

Use `docker compose stop` to stop the stack. Keep the data volumes, runtime configuration, and recordings when recreating containers. Quick Start uses a separate database from the standard Compose project. Back up the existing database before changing its major version or moving to a different Compose volume.

For example, the standard stack's sample database and user are both named `custompbx`. Substitute the actual values and use the same Compose file as the running database.

```bash
docker compose exec -T postgres pg_dump -U custompbx -Fc -f /tmp/custompbx.dump custompbx
docker compose cp postgres:/tmp/custompbx.dump ./custompbx.dump
```

## Install the release binary

1. Download the Linux binary for your architecture. [CustomPBX releases](https://github.com/custompbx/custompbx/releases)
2. Create a PostgreSQL role and database for CustomPBX. On a PostgreSQL host where you use `sudo -u postgres`, the following commands prompt for a password and give the application role ownership of the new database.

   ```bash
   sudo -u postgres createuser --pwprompt custompbx
   sudo -u postgres createdb --owner=custompbx custompbx
   ```

3. Copy `config.example.json` from the same source version as the binary. Configure `database`, then point `freeswitch.esl` at your FreeSWITCH event socket. Use a `freeswitch.switchname` that matches the instance you manage. Configure the web and XML Curl listeners and certificate paths for your hosts. [Example configuration](https://github.com/custompbx/custompbx/blob/main/config.example.json)
4. Start the binary with the path to your configuration.

   ```bash
   CUSTOMPBX_CONFIG=/etc/custompbx/config.json ./cpbx
   ```

5. On builds with generated first-login credentials, read `initial_admin_password` next to the active `config.json`. Open `/cweb/` on the web listener and sign in as `admin`. For v0.3.1, follow the legacy first-login steps in [Standard Docker Compose](#standard-docker-compose). Change the password in **Profile**.

### Connect FreeSWITCH XML Curl

Enable `mod_xml_curl` on FreeSWITCH when you want it to fetch managed configuration from CustomPBX. In `xml_curl.conf.xml`, set the gateway URL to the address of the CustomPBX XML Curl listener **as seen by FreeSWITCH**. The typical route is `/conf/config`. Use the bindings you intend to manage.

```xml
<param name="gateway-url" value="https://pbx.example.net:8081/conf/config"
       bindings="configuration|directory|dialplan"/>
```

Load or reload the module after changing the binding. ESL and XML Curl use different connections. A working ESL connection confirms that CustomPBX can receive FreeSWITCH events. XML Curl requires FreeSWITCH to reach the XML listener and trust its certificate. [Example XML Curl configuration](https://github.com/custompbx/custompbx/blob/main/docker/fs_conf/xml_curl.conf.xml)

When importing live configuration from FreeSWITCH, global variable references may already be resolved to their values. Use the original XML when you want to preserve those references. See [Configuration and diagnostics](features.md) for Directory, Dialplan, and module workflows.
