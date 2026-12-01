# Configuration and diagnostics

These workflows describe the current editor. Checkouts and releases may expose different tabs, filters, and shortcuts. For installation, ports, and first login, see [Installation and first login](install.md).

## Manage FreeSWITCH configuration

### Directory

1. Open **Directory → Domains** and import an existing directory or create a domain.
2. Open **Directory → Users**, choose that domain, and add an extension. In builds with **Paste a list**, use it in the **Add** tab for multiple extensions.
3. Edit **Variables** on the domain or extension. The editor suggests standard FreeSWITCH variables and names already used on the current instance.

A Directory user is the FreeSWITCH identity that a web user can use for the built-in phone. See [Set up WebRTC calls](Setup-WebRTC-calls).

### Modules and profiles

In **Configuration → Modules**, use **Add configurations** to create blank configuration or import settings from the connected FreeSWITCH instance. Use **Import from XML** to preserve values and variable references from a source file. **Available modules** uses the connected FreeSWITCH inventory. The post-load editor uses that inventory for module name suggestions.

Sofia and Verto profiles have their own settings and parameter lists. For Verto, the same parameter name can appear in a profile with different **Secure** values. This lets you keep the `bind-local` entries for the standard and secure listeners together. An edit marked disabled in CustomPBX is excluded from active configuration when rendering the associated FreeSWITCH setting.

### Dialplan

Open **Dialplan → Contexts** and select the context you want to edit. Use **Import from XML** to paste or upload FreeSWITCH XML.

| Imported XML | How the destination is chosen |
| --- | --- |
| A document or fragment with `<context>` elements | Context names come from the XML |
| One or more standalone `<extension>` elements | Select an existing **Target context** before importing |

In the extension editor, open a condition to edit the field and expression. The **Field** input suggests caller fields and `${variable}` references. **Actions** and **Antiactions** suggest application names from FreeSWITCH. Review the saved order and enabled states in the selected context before placing a call.

## Trace a call through the Dialplan

1. Open **Dialplan → Contexts → Call trace**.
2. Enter a caller ID in **From**, a destination number in **To**, or both. If both are filled, the call must match both fields.
3. Select **Start trace** and place a call. The first matching call is tracked by channel UUID. Waiting expires after 90 seconds. A capture ends at hangup, when stopped, or after three minutes.
4. Review the conditions, matching extensions, actions, and related FreeSWITCH log lines.

In **internal mode**, CustomPBX's Go matcher selects the matching dialplan and the trace shows the evaluated conditions and actions it returned. In **static mode**, the decisions come from FreeSWITCH's XML dialplan log. For a useful static trace, enable FreeSWITCH DEBUG logging and set `freeswitch.esl.collect_logs` to `7` in CustomPBX. ESL events can show application start and completion, responses when FreeSWITCH provides them, and the hangup cause.

## Use FS_CLI

Open **FS_CLI** in the UI and focus the command field. Start typing to see APIs and syntax reported by the connected FreeSWITCH instance through `show api as json`. Use the arrow keys and Enter to insert a suggestion, add arguments, then run the command. The Dialplan action editor uses the separate FreeSWITCH application catalog for actions such as `answer` and `playback`.

## Read the dashboard across hosts

The dashboard identifies metrics from CustomPBX and FreeSWITCH even when they run on different hosts or in separate containers.

| Source | What you can read |
| --- | --- |
| CustomPBX process | CPU, resident memory, uptime, and goroutines |
| CustomPBX environment | CPU, memory, and the filesystem containing the active configuration |
| FreeSWITCH ESL heartbeat | Session capacity and rates, uptime, and the CPU information visible to FreeSWITCH |
| Channel activity | The recent time series while the page is open, including gaps during a disconnect |

FreeSWITCH's heartbeat goes stale after 65 seconds. Use a host or container monitoring agent on the FreeSWITCH side if you need that host's disk or memory metrics. CustomPBX environment values are measured on the CustomPBX side.

## Investigate CDR, logs, and SIP signaling

| Page | Search and inspection workflow |
| --- | --- |
| **CDR** | Choose a time range and filters. Open **Details** for call fields, duration, and hangup cause. Use **Settings** to configure the CDR data source and the recording path when your records contain recordings. |
| **Logs** | Search collected FreeSWITCH messages and open **Details** for the full body and source fields. Use previous and next record controls to review nearby entries. |
| **HEP** | Choose fields and operators, add filters, then search. Select one or more SIP Call-IDs to open the signaling diagram. Inspect the packets and copy a message payload from **Details**. |

CDR requires a configured database and records written by the switch. Logs require an ESL connection and log collection in `freeswitch.esl.collect_logs`. HEP requires a sender targeting the UDP listener configured in `freeswitch.hep_collector`. For a sender outside the collector's container network, expose that UDP port to the sender.

## Web sign-in

On builds with login throttling, five failed password attempts from the same IP in five minutes pause further attempts for one minute. The login form shows the remaining time. A reverse proxy that connects from a single address shares that limit across the users behind it. The limit is maintained in each CustomPBX process.
