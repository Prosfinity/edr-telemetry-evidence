# Linux — evidence per row

All times UTC. Every row links to its sanitized raw record in [raw/](https://github.com/Prosfinity/edr-telemetry-evidence/tree/main/linux/raw). Record ids are the production ids in the vendor lab tenant and can be rechecked live on request.

| Sub-Category | Status | Endpoint | Event time (UTC) |
|---|---|---|---|
| [Process Creation](#process-creation) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [Process Termination](#process-termination) | Partially | LIN-ROCKY10-X64 | 2026-11-30 12:26:28.431 |
| [File Creation](#file-creation) | Partially | LIN-DEBIAN12 | 2026-11-30 13:56:19.821 |
| [File Modification](#file-modification) | Partially | LIN-DEBIAN12 | 2026-12-01 01:39:41.526 |
| [File Deletion](#file-deletion) | Partially | LIN-ROCKY10-ARM | 2026-11-30 12:28:35.516 |
| [User Logon](#user-logon) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 23:15:10.558 |
| [User Logoff](#user-logoff) | Via EventLogs | LIN-DEBIAN12 | 2026-11-29 04:51:25.828 |
| [Logon Failed](#logon-failed) | Via EventLogs | LIN-ROCKY10-X64 | 2026-11-27 02:04:52.935 |
| [Script Content](#script-content) | Partially | LIN-ROCKY10-ARM | 2026-11-30 13:10:16.628 |
| [Network Connection](#network-connection) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:28:38.596 |
| [DNS Query](#dns-query) | Partially | LIN-ROCKY10-ARM | 2026-11-30 12:28:29.880 |
| [Scheduled Task](#scheduled-task) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:28:30.369 |
| [User Account Created](#user-account-created) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.872 |
| [User Account Modified](#user-account-modified) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.882 |
| [User Account Deleted](#user-account-deleted) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.912 |
| [Driver Load](#driver-load) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 14:01:00.133 |
| [eBPF Event](#ebpf-event) | Via EventLogs | LIN-DEBIAN13 | 2026-11-30 09:22:56.665 |
| [Process Access](#process-access) | Via EventLogs | LIN-ALMA9 | 2026-11-27 14:33:45.186 |
| [Process Tampering](#process-tampering) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-27 15:04:51.180 |
| [Memory-Backed File Creation](#memory-backed-file-creation) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:28:35.536 |
| [Service Creation](#service-creation) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:28:30.379 |
| [Service Modification](#service-modification) | Partially | LIN-ROCKY10-ARM | 2026-11-30 12:28:30.379 |
| [Service Deletion](#service-deletion) | Via EventLogs | LIN-ROCKY10-ARM | 2026-11-30 12:28:30.379 |
| [Agent Stop](#agent-stop) | Partially | LIN-ALMA9 | 2026-11-26 10:30:54 |
| [MD5](#md5) | Yes | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [SHA](#sha) | Yes | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [Fuzzy Hash](#fuzzy-hash) | Yes | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [File Entropy](#file-entropy) | Yes | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [File Header Bytes](#file-header-bytes) | Yes | LIN-ROCKY10-ARM | 2026-11-30 12:54:06.862 |
| [File Size](#file-size) | Yes | LIN-DEBIAN12 | 2026-11-30 13:56:19.821 |
| [Network Socket Listen](#network-socket-listen) | Partially | LIN-ROCKY10-ARM | 2026-11-30 14:55:41 |
| [Image Load](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [Raw Access Read](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [Agent Start](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |

### Process Creation

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): useradd -r -M -s /sbin/nologin edrtest03 |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd execve (rules installed by the agent) |
| Table (raw export) | `hunt_process_launch` — [process-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/process-creation.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `image` = `"/usr/sbin/useradd"`<br>`command_line` = `"useradd -r -M -s /sbin/nologin edrtest03"`<br>`account` = `"labuser"`<br>`sha256` = `"179da616bf6977da1f5f9f311b7c6f282b8b230c854adf238cdf9c75662600b9"` |
| Rationale | Read from the audit log the agent configures. |

### Process Termination

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Routine activity (a systemd worker process ending) |
| Event time (UTC) | 2026-11-30 12:26:28.431 |
| Endpoint | LIN-ROCKY10-X64 — Rocky Linux 10.2 x86_64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent /proc poll |
| Table (raw export) | `hunt_event` — [process-termination.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/process-termination.json) |
| Portal query | Search › LIN-ROCKY10-X64 › Activity › process_end › window 2026-11-30 12:21 – 12:36 UTC |
| Time to searchable | 1 s |
| Observed fields | `subject` = `"/usr/lib/systemd/systemd-userwork"`<br>`pid` = `"1241184"` |
| Rationale | Polled every 5 s for processes seen starting; the end time is within 5 s. |

### File Creation

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Lab activity: tar xzf extracting shared libraries |
| Event time (UTC) | 2026-11-30 13:56:19.821 |
| Endpoint | LIN-DEBIAN12 — Debian 12 aarch64, kernel 6.1.0-57-cloud-arm64 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on, Malware Protection on |
| Event source | Agent fanotify watch (needs Malware Protection on) |
| Table (raw export) | `hunt_file_written` — [file-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-creation.json) |
| Portal query | Search › LIN-DEBIAN12 › Files written › window 2026-11-30 13:51 – 14:06 UTC |
| Time to searchable | 290 s |
| Observed fields | `path` = `"/home/labuser/b174/localmodel/dist/arm64/local-model/_internal/scipy/linalg/_decomp_lu_cython.cpython-312-aarch64-linux-gnu.so"`<br>`sha256` = `"b21a40c170c6b613a140149382a8545f7b2633b569aad33fb8ef77acb846328c"`<br>`size` = `217048`<br>`writer` = `"/usr/bin/tar"`<br>`writer_command_line` = `"tar xzf s.tgz"` |
| Rationale | Programs, libraries and scripts written, with the writing program; only when Malware Protection is switched on. |

### File Modification

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-12-01: appended a line to the existing script /tmp/edrmod.sh at 01:39:20.770 UTC (it was first recorded at 01:33:35, record 47826, included in the raw export) |
| Event time (UTC) | 2026-12-01 01:39:41.526 |
| Endpoint | LIN-DEBIAN12 — Debian 12 aarch64, kernel 6.1.0-57-cloud-arm64 |
| Agent build at that time | 0.9.175 |
| Policy | Default policy, Threat Hunting on, Malware Protection on |
| Event source | Agent fanotify watch (needs Malware Protection on) |
| Table (raw export) | `hunt_file_written` — [file-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-modification.json) |
| Portal query | Search › LIN-DEBIAN12 › Files written › window 2026-12-01 01:34 – 01:49 UTC |
| Time to searchable | 182 s |
| Observed fields | `path` = `"/tmp/edrmod.sh"`<br>`sha256` = `"024507c705859e4f1ddc549d8e57bee56d312c46b0187b7c7706c347dbdd5b41"`<br>`size` = `31`<br>`writer` = `"/usr/bin/dash"`<br>`writer_command_line` = `"sh -c date -u +\"modexisting %FT%T.%3NZ\"; echo \"echo 3\" >> /tmp/edrmod.sh; sha256sum /tmp/edrmod.sh; stat -c \"%s %w %y\" /tmp/edrmod.sh"` |
| Rationale | A write that changes a program, library or script gives a new written-file record with the new SHA-256, size and the writing program, so a modification shows as the same path with a new hash. Not labelled as a modification, writes within a few seconds are combined into one record, the same content is kept once an hour, and other file types are not covered. |

### File Deletion

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): rm /var/tmp/edrtest.txt |
| Event time (UTC) | 2026-11-30 12:28:35.516 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd unlink/unlinkat |
| Table (raw export) | `hunt_event` — [file-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-deletion.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › file_delete › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 3 s |
| Observed fields | `subject` = `"/var/tmp/edrtest.txt"`<br>`image` = `"/usr/bin/rm"` |
| Rationale | /tmp, /var/tmp, /dev/shm and /var/log only. |

### User Logon

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | SSH logon |
| Event time (UTC) | 2026-11-30 23:15:10.558 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.175 |
| Policy | Default policy, Threat Hunting on |
| Event source | auth log / journal (sshd) |
| Table (raw export) | `hunt_sign_in` — [user-logon.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/user-logon.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Sign-ins › window 2026-11-30 23:10 – 23:25 UTC |
| Time to searchable | 121 s |
| Observed fields | `operation` = `"logon"`<br>`kind` = `"ssh"`<br>`account` = `"labuser"`<br>`process` = `"/usr/libexec/openssh/sshd-session"` |
| Rationale | Read from the system log. |

### User Logoff

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | SSH logoff |
| Event time (UTC) | 2026-11-29 04:51:25.828 |
| Endpoint | LIN-DEBIAN12 — Debian 12 aarch64, kernel 6.1.0-57-cloud-arm64 |
| Agent build at that time | 0.9.172 |
| Policy | Default policy, Threat Hunting on |
| Event source | auth log / journal (sshd) |
| Table (raw export) | `hunt_sign_in` — [user-logoff.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/user-logoff.json) |
| Portal query | Search › LIN-DEBIAN12 › Sign-ins › window 2026-11-29 04:46 – 05:01 UTC |
| Time to searchable | 25 s |
| Observed fields | `operation` = `"logoff"`<br>`kind` = `"ssh"`<br>`account` = `"labuser"`<br>`source_address` = `"10.5.0.2"` |
| Rationale | Read from the system log. |

### Logon Failed

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Failed SSH logon for the non-existent account svc_backup |
| Event time (UTC) | 2026-11-27 02:04:52.935 |
| Endpoint | LIN-ROCKY10-X64 — Rocky Linux 10.2 x86_64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.166 |
| Policy | Default policy, Threat Hunting on |
| Event source | auth log / journal (sshd) |
| Table (raw export) | `hunt_sign_in` — [logon-failed.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/logon-failed.json) |
| Portal query | Search › LIN-ROCKY10-X64 › Sign-ins › window 2026-11-27 01:59 – 02:14 UTC |
| Time to searchable | 215 s |
| Observed fields | `operation` = `"logon-failed"`<br>`account` = `"svc_backup"`<br>`event_id` = `4625` |
| Rationale | Read from the system log. |

### Script Content

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): sh /tmp/edrtest_c.sh |
| Event time (UTC) | 2026-11-30 13:10:16.628 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (reads the script file named on an interpreter command line) |
| Table (raw export) | `hunt_event` — [script-content.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/script-content.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › script_block › window 2026-11-30 13:05 – 13:20 UTC |
| Time to searchable | 26 s |
| Observed fields | `subject` = `"/tmp/edrtest_c.sh"`<br>`body` = `"#!/bin/sh\necho edr-telemetry-script-test-c\nsleep 5\n"`<br>`image` = `"/usr/bin/bash"` |
| Rationale | A script deleted within about a second of starting can be missed. |

### Network Connection

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): curl https://example.org |
| Event time (UTC) | 2026-11-30 12:28:38.596 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd connect |
| Table (raw export) | `endpoint_network_activity` — [network-connection.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/network-connection.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Network (per program) › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | n/a |
| Observed fields | `process` = `"curl"`<br>`remote_ip` = `"104.20.23.154"`<br>`remote_port` = `443`<br>`first_seen` = `"2026-11-30 12:28:38.596"`<br>`last_seen` = `"2026-11-30 15:29:37.424"` |
| Rationale | One record per program, peer and port with first and last seen, from the audit log. |

### DNS Query

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): getent hosts example.org |
| Event time (UTC) | 2026-11-30 12:28:29.880 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent DNS response listener |
| Table (raw export) | `hunt_event` — [dns-query.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/dns-query.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › dns_query › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 9 s |
| Observed fields | `subject` = `"example.org"`<br>`detail` = `{"query_name": "example.org"}` |
| Rationale | Names and answers; the asking process is not known. |

### Scheduled Task

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): wrote /etc/cron.d/edrtest |
| Event time (UTC) | 2026-11-30 12:28:30.369 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd file watch on cron paths |
| Table (raw export) | `hunt_event` — [scheduled-task.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/scheduled-task.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › persistence_change › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 8 s |
| Observed fields | `action` = `"added"`<br>`subject` = `"edrtest"`<br>`detail` = `{"name": "edrtest", "path": "/etc/cron.d/edrtest", "type": "cron", "account": "labuser", "by_image": "/usr/bin/bash", "process_start_time": "123443300"}` |
| Rationale | Cron files added, changed and removed, from audit file watches. |

### User Account Created

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): useradd edrtest03 |
| Event time (UTC) | 2026-11-30 12:54:06.872 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd ADD_USER / USER_MGMT / DEL_USER |
| Table (raw export) | `hunt_event` — [user-account-created.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/user-account-created.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › account_change › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `action` = `"created"`<br>`subject` = `"edrtest03"`<br>`account` = `"edrtest03"` |
| Rationale | Read from the audit log. |

### User Account Modified

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): usermod -c test edrtest03 |
| Event time (UTC) | 2026-11-30 12:54:06.882 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd ADD_USER / USER_MGMT / DEL_USER |
| Table (raw export) | `hunt_event` — [user-account-modified.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/user-account-modified.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › account_change › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `action` = `"changed"`<br>`subject` = `"uid 500"`<br>`account` = `"uid 500"` |
| Rationale | Read from the audit log. |

### User Account Deleted

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): userdel edrtest03 |
| Event time (UTC) | 2026-11-30 12:54:06.912 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd ADD_USER / USER_MGMT / DEL_USER |
| Table (raw export) | `hunt_event` — [user-account-deleted.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/user-account-deleted.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › account_change › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `action` = `"deleted"`<br>`subject` = `"uid 500"`<br>`account` = `"uid 500"` |
| Rationale | Read from the audit log. |

### Driver Load

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30: modprobe dummy |
| Event time (UTC) | 2026-11-30 14:01:00.133 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.174 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd finit_module/init_module (rule added in 0.9.174) |
| Table (raw export) | `hunt_event` — [driver-load.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/driver-load.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › driver_load › window 2026-11-30 13:56 – 14:11 UTC |
| Time to searchable | 189 s |
| Observed fields | `subject` = `"dummy"`<br>`detail.name` = `"dummy"` |
| Rationale | Read from the audit log. |

### eBPF Event

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Routine activity (runc loading a BPF program for a container) |
| Event time (UTC) | 2026-11-30 09:22:56.665 |
| Endpoint | LIN-DEBIAN13 — Debian 13 aarch64, kernel 6.12.115+deb13.1-cloud-arm64 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd bpf |
| Table (raw export) | `hunt_event` — [ebpf-event.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/ebpf-event.json) |
| Portal query | Search › LIN-DEBIAN13 › Activity › bpf_load › window 2026-11-30 09:17 – 09:32 UTC |
| Time to searchable | 186 s |
| Observed fields | `subject` = `"/usr/local/bin/runc"`<br>`image` = `"/usr/local/bin/runc"`<br>`detail` = `{"prog_id": 464}` |
| Rationale | Read from the audit log. |

### Process Access

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Lab test run: python3 attaching to another process with ptrace |
| Event time (UTC) | 2026-11-27 14:33:45.186 |
| Endpoint | LIN-ALMA9 — AlmaLinux 9.8 aarch64, kernel 5.14.0-687.36.1.el9_8 |
| Agent build at that time | 0.9.168 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd ptrace |
| Table (raw export) | `hunt_event` — [process-access.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/process-access.json) |
| Portal query | Search › LIN-ALMA9 › Activity › process_access › window 2026-11-27 14:28 – 14:43 UTC |
| Time to searchable | 159 s |
| Observed fields | `image` = `"/usr/bin/python3.9"`<br>`detail` = `{"access": "ptrace_attach", "login_user": "labuser", "target_pid": 1423935}` |
| Rationale | Read from the audit log. |

### Process Tampering

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Lab test run: writing into the memory of a sleep process |
| Event time (UTC) | 2026-11-27 15:04:51.180 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.169 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd ptrace poke / process_vm_writev |
| Table (raw export) | `hunt_event` — [process-tampering.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/process-tampering.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › process_tampering › window 2026-11-27 14:59 – 15:14 UTC |
| Time to searchable | 22 s |
| Observed fields | `image` = `"/usr/bin/sleep"`<br>`detail` = `{"source_pid": 1256960, "target_pid": 1256967, "tamper_type": "process_vm_writev", "source_image": "/usr/bin/python3.12"}` |
| Rationale | Read from the audit log. |

### Memory-Backed File Creation

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): python3 os.memfd_create() |
| Event time (UTC) | 2026-11-30 12:28:35.536 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd memfd_create |
| Table (raw export) | `hunt_event` — [memory-backed-file-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/memory-backed-file-creation.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › memfd_create › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 3 s |
| Observed fields | `subject` = `"/usr/bin/python3.12"`<br>`image` = `"/usr/bin/python3.12"` |
| Rationale | Read from the audit log. |

### Service Creation

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): wrote /etc/systemd/system/edrtest.service |
| Event time (UTC) | 2026-11-30 12:28:30.379 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd file watch on systemd unit paths |
| Table (raw export) | `hunt_event` — [service-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/service-creation.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › persistence_change › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 8 s |
| Observed fields | `action` = `"added"`<br>`subject` = `"edrtest.service"` |
| Rationale | Read from audit file watches. |

### Service Modification

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): edited edrtest.service |
| Event time (UTC) | 2026-11-30 12:28:30.379 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd file watch on systemd unit paths |
| Table (raw export) | `hunt_event` — [service-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/service-modification.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › persistence_change › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 8 s |
| Observed fields | `action` = `"changed"`<br>`subject` = `"edrtest.service"` |
| Rationale | Seen as the unit file changing. |

### Service Deletion

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Scripted test on 2026-11-30 (shell over SSH): removed edrtest.service |
| Event time (UTC) | 2026-11-30 12:28:30.379 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | auditd file watch on systemd unit paths |
| Table (raw export) | `hunt_event` — [service-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/service-deletion.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Activity › persistence_change › window 2026-11-30 12:23 – 12:38 UTC |
| Time to searchable | 8 s |
| Observed fields | `action` = `"removed"`<br>`subject` = `"edrtest.service"` |
| Rationale | Read from audit file watches. |

### Agent Stop

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Planned stop before a self-update (LIN-ALMA9) and a machine shutdown (LIN-ROCKY10-X64) |
| Event time (UTC) | 2026-11-26 10:30:54 |
| Endpoint | LIN-ALMA9 — AlmaLinux 9.8 aarch64, kernel 5.14.0-687.36.1.el9_8 |
| Agent build at that time | 0.9.166 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent lifecycle report to the server |
| Table (raw export) | `endpoint_lifecycle_event` — [agent-stop.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/agent-stop.json) |
| Portal query | Search › LIN-ALMA9 › Endpoint › Agent events › window 2026-11-26 10:25 – 10:40 UTC |
| Time to searchable | n/a |
| Observed fields | `event` = `"stopped"`<br>`reason` = `"maintenance"`<br>`occurred_at` = `"2026-11-26T10:30:54+00:00"` |
| Rationale | Planned stops, signals and shutdowns are reported; agent start is not a separate record on Linux. (Was proposed as No in the first PR revision.) |

### MD5

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (computed from the program file) |
| Table (raw export) | `hunt_process_launch` — [md5.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/md5.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `md5` = `"14398bf1511efe1be108375dcbf878eb"` |
| Rationale | Computed by the agent itself. |

### SHA

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (computed from the program file) |
| Table (raw export) | `hunt_process_launch` — [sha.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/sha.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `sha256` = `"179da616bf6977da1f5f9f311b7c6f282b8b230c854adf238cdf9c75662600b9"` |
| Rationale | Computed by the agent itself. |

### Fuzzy Hash

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (computed from the program file) |
| Table (raw export) | `hunt_process_launch` — [fuzzy-hash.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/fuzzy-hash.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `fuzzy_hash` = `"3072:b2AcHoktYjHYLCTtQSSIUlMXKEu6goOeU7pgGztdyuhbG:SAYokBCxBXRRgveU7pgG"` |
| Rationale | Computed by the agent itself. |

### File Entropy

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (computed from the program file) |
| Table (raw export) | `hunt_process_launch` — [file-entropy.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-entropy.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `entropy` = `5.479` |
| Rationale | Computed by the agent itself. |

### File Header Bytes

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 12:54:06.862 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent (computed from the program file) |
| Table (raw export) | `hunt_process_launch` — [file-header-bytes.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-header-bytes.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Process launches › window 2026-11-30 12:49 – 13:04 UTC |
| Time to searchable | 83 s |
| Observed fields | `header_bytes` = `"7f454c460201010000000000000000000300b70001000000408d000000000000"` |
| Rationale | Computed by the agent itself. |

### File Size

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same record as File Creation |
| Event time (UTC) | 2026-11-30 13:56:19.821 |
| Endpoint | LIN-DEBIAN12 — Debian 12 aarch64, kernel 6.1.0-57-cloud-arm64 |
| Agent build at that time | 0.9.173 |
| Policy | Default policy, Threat Hunting on, Malware Protection on |
| Event source | Agent |
| Table (raw export) | `hunt_file_written` — [file-size.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/file-size.json) |
| Portal query | Search › LIN-DEBIAN12 › Files written › window 2026-11-30 13:51 – 14:06 UTC |
| Time to searchable | 290 s |
| Observed fields | `size` = `217048` |
| Rationale | Computed by the agent itself. |

### Network Socket Listen

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Periodic posture report |
| Event time (UTC) | 2026-11-30 14:55:41 |
| Endpoint | LIN-ROCKY10-ARM — Rocky Linux 10.2 aarch64, kernel 6.12.0-211.16.1.el10_2 |
| Agent build at that time | 0.9.174 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent Security Posture report |
| Table (raw export) | `endpoint_posture (report_json)` — [network-socket-listen.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/linux/raw/network-socket-listen.json) |
| Portal query | Search › LIN-ROCKY10-ARM › Endpoint › Security posture › Listening ports |
| Time to searchable | n/a |
| Observed fields | `port` = `"see raw"`<br>`binds` = `"see raw"`<br>`processes` = `"see raw"` |
| Rationale | Listening ports with their program in the posture report, not as a separate event per socket. |
