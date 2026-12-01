# AIShieldNet — EDR-Telemetry evidence

Evidence for [tsale/EDR-Telemetry#231](https://github.com/tsale/EDR-Telemetry/pull/231) (AIShieldNet by Prosfinity), following the [direct-test checklist](https://www.edr-telemetry.com/contribute#evidence-requirements).

- [Windows rows](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/README.md) — one section per claimed row: test action, UTC time, endpoint, OS build, agent build at that time, policy, event source, table, Portal query and window, observed fields, rationale, and the sanitized raw record.
- [Linux rows](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/README.md) — the same for Linux.
- [Rows proposed as No](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) — sources, queries, window and endpoints searched.

## Endpoints

| Label | OS | Build | Agent builds during the evidence window |
|---|---|---|---|
| WIN-LAB-1 | Windows 11 Pro 23H2 | 10.0.22631 | 2.2.145, 2.2.156, 2.2.157 |
| WIN-LAB-2 | Windows 11 Home 25H2 | 10.0.26200 | 2.2.141, 2.2.142, 2.2.155, 2.2.156 |
| WIN-LAB-3 | Windows 11 Pro 23H2 | 10.0.22631 | 2.2.137, 2.2.138 |
| LIN-ROCKY10-ARM | Rocky Linux 10.2 aarch64 | kernel 6.12.0-211.16.1.el10_2 | 0.9.169, 0.9.173, 0.9.174, 0.9.175 |
| LIN-ROCKY10-X64 | Rocky Linux 10.2 x86_64 | kernel 6.12.0-211.16.1.el10_2 | 0.9.166, 0.9.173, 0.9.174 |
| LIN-DEBIAN12 | Debian 12 aarch64 | kernel 6.1.0-57-cloud-arm64 | 0.9.172, 0.9.173, 0.9.174, 0.9.175 |
| LIN-DEBIAN13 | Debian 13 aarch64 | kernel 6.12.115+deb13.1-cloud-arm64 | 0.9.173, 0.9.174 |
| LIN-ALMA9 | AlmaLinux 9.8 aarch64 | kernel 5.14.0-687.36.1.el9_8 | 0.9.166, 0.9.168 |

Agent build per record is taken from the server's update records (Windows) and the package logs on each machine (Linux).

## How the records were exported

Each record was read from the production lab tenant's database (the same tables the Portal's Search page queries) on 2026-12-01 and sanitized:

- tenant name, machine ids, host names, user names and private addresses replaced by lab labels (`WIN-LAB-1`, `labuser`, `10.50.0.x`, …);
- USB serials and token ids replaced by `<redacted>`;
- internal row keys dropped; record `id` kept so a record can be shown live.

All times are UTC. A few server-side columns are stored in Hong Kong time (UTC+8); they were converted to UTC in the exports (`endpoint_network_activity.first_seen/last_seen`, `endpoint_lifecycle_event.received_at`, `installation_token_endpoint.*_used_at`, `endpoint.last_seen`).

## Policy

Default policy with Threat Hunting switched on. Linux written-file records (File Creation, File Modification, File Size) additionally need Malware Protection on. All three Windows lab machines also run Sysmon; rows whose record came from Sysmon or the Windows event logs are proposed as *Via EventLogs*.

## Which collector produced a record

Each row's *Event source* names the collector. On Windows, records from the agent's own ETW session also carry `extra.source` or `detail.source`: `etw` = only the agent's session saw it; `etw,sysmon` = the agent's session saw it and the matching Sysmon event was merged in. Records read from Sysmon or the Windows event logs have no `source` value (sign-ins carry the Windows `event_id`). The agent's other collectors (NTFS change journal, persistence inventory, WMI device watcher, policy-file watch, lifecycle reports) and all Linux records also have no `source` field; for those, the *Event source* line on the row is the reference.

## Grading

As answered on [#230](https://github.com/tsale/EDR-Telemetry/issues/230): records read from Sysmon, the Windows event logs or auditd → *Via EventLogs*; records from the agent's own collection (its ETW session, NTFS change-journal reader, SAM-key watch, DNS listener, fanotify, /proc, lifecycle reports) → *Yes* or *Partially*.

## Changes against the first PR revision

- Windows **USB Device Unmount**: No → Yes (removal record found, see the row).
- Linux **Agent Stop**: No → Partially (stop and shutdown records found).
- Linux **File Modification**: No → Partially (a write to an existing script gives a new written-file record; direct test on 2026-12-01).
- Windows **Agent Uninstall**: now backed by the token-approved uninstall record.
- Corrected times: Windows Account Login was 12:53:02 UTC (first revision said 13:53).
