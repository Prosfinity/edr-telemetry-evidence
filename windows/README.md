# Windows — evidence per row

All times UTC. Every row links to its sanitized raw record in [raw/](https://github.com/Prosfinity/edr-telemetry-evidence/tree/main/windows/raw). Record ids are the production ids in the vendor lab tenant and can be rechecked live on request.

| Sub-Category | Status | Endpoint | Event time (UTC) |
|---|---|---|---|
| [Process Creation](#process-creation) | Yes | WIN-LAB-1 | 2026-11-30 13:33:27.383 |
| [Process Termination](#process-termination) | Yes | WIN-LAB-1 | 2026-11-30 13:33:29.434 |
| [Process Access](#process-access) | Via EventLogs | WIN-LAB-1 | 2026-11-30 12:53:08.990 |
| [Image/Library Loaded](#imagelibrary-loaded) | Yes | WIN-LAB-1 | 2026-11-30 13:33:27.438 |
| [Remote Thread Creation](#remote-thread-creation) | Via EventLogs | WIN-LAB-1 | 2026-11-29 09:28:39.228 |
| [Process Tampering Activity](#process-tampering-activity) | Via EventLogs | WIN-LAB-2 | 2026-11-30 01:36:40.568 |
| [File Creation](#file-creation) | Partially | WIN-LAB-1 | 2026-11-30 13:33:29.440 |
| [File Deletion](#file-deletion) | Partially | WIN-LAB-1 | 2026-11-30 13:33:29.455 |
| [File Renaming](#file-renaming) | Partially | WIN-LAB-1 | 2026-11-30 13:33:30.426 |
| [Local Account Creation](#local-account-creation) | Yes | WIN-LAB-1 | 2026-11-30 15:01:24.157 |
| [Local Account Modification](#local-account-modification) | Partially | WIN-LAB-1 | 2026-11-30 15:01:24.157 |
| [Local Account Deletion](#local-account-deletion) | Yes | WIN-LAB-1 | 2026-11-30 15:01:28.489 |
| [Account Login](#account-login) | Via EventLogs | WIN-LAB-1 | 2026-11-30 12:53:02.599 |
| [Account Logoff](#account-logoff) | Via EventLogs | WIN-LAB-1 | 2026-11-30 13:31:35.283 |
| [TCP Connection](#tcp-connection) | Yes | WIN-LAB-1 | 2026-11-30 13:33:29.530 |
| [UDP Connection](#udp-connection) | Yes | WIN-LAB-1 | 2026-11-30 13:33:32.903 |
| [DNS Query](#dns-query) | Yes | WIN-LAB-1 | 2026-11-30 13:33:32.843 |
| [File Downloaded](#file-downloaded) | Yes | WIN-LAB-1 | 2026-11-30 15:01:06.101 |
| [MD5](#md5) | Via EventLogs | WIN-LAB-1 | 2026-11-30 13:33:27.383 |
| [SHA](#sha) | Yes | WIN-LAB-1 | 2026-11-30 13:33:27.383 |
| [IMPHASH](#imphash) | Via EventLogs | WIN-LAB-1 | 2026-11-30 13:33:27.383 |
| [Key/Value Creation](#keyvalue-creation) | Yes | WIN-LAB-1 | 2026-11-30 13:33:29.458 |
| [Key/Value Modification](#keyvalue-modification) | Yes | WIN-LAB-1 | 2026-11-30 13:33:29.463 |
| [Key/Value Deletion](#keyvalue-deletion) | Yes | WIN-LAB-1 | 2026-11-30 13:33:29.464 |
| [Scheduled Task Creation](#scheduled-task-creation) | Yes | WIN-LAB-1 | 2026-11-30 13:33:30.002 |
| [Scheduled Task Modification](#scheduled-task-modification) | Yes | WIN-LAB-1 | 2026-11-30 13:33:30.001 |
| [Scheduled Task Deletion](#scheduled-task-deletion) | Yes | WIN-LAB-1 | 2026-11-30 13:33:30.603 |
| [Service Creation](#service-creation) | Yes | WIN-LAB-1 | 2026-11-30 13:33:30.612 |
| [Service Modification](#service-modification) | Partially | WIN-LAB-1 | 2026-11-30 13:33:30.612 |
| [Service Deletion](#service-deletion) | Yes | WIN-LAB-1 | 2026-11-30 13:33:30.727 |
| [Driver Loaded](#driver-loaded) | Yes | WIN-LAB-2 | 2026-11-30 04:28:17.937 |
| [Driver Unloaded](#driver-unloaded) | Yes | WIN-LAB-2 | 2026-11-30 04:28:23.208 |
| [Virtual Disk Mount](#virtual-disk-mount) | Yes | WIN-LAB-2 | 2026-11-30 04:28:25.079 |
| [USB Device Mount](#usb-device-mount) | Yes | WIN-LAB-2 | 2026-11-28 06:36:28.416 |
| [USB Device Unmount](#usb-device-unmount) | Yes | WIN-LAB-2 | 2026-11-28 06:45:20.389 |
| [Group Policy Modification](#group-policy-modification) | Partially | WIN-LAB-3 | 2026-11-27 13:42:57.104 |
| [Volume Shadow Copy Deletion](#volume-shadow-copy-deletion) | Via EventLogs | WIN-LAB-3 | 2026-11-27 15:20:12.119 |
| [Pipe Creation](#pipe-creation) | Via EventLogs | WIN-LAB-2 | 2026-11-30 12:13:01.565 |
| [Pipe Connection](#pipe-connection) | Via EventLogs | WIN-LAB-2 | 2026-11-30 10:10:39.423 |
| [Agent Start](#agent-start) | Partially | WIN-LAB-1 | 2026-11-30 14:39:40 |
| [Agent Stop](#agent-stop) | Partially | WIN-LAB-1 | 2026-11-30 14:39:34 |
| [Agent Install](#agent-install) | Yes | WIN-LAB-2 | 2026-11-30 15:00:14.127 |
| [Agent Uninstall](#agent-uninstall) | Partially | WIN-LAB-2 | 2026-11-30 13:55:51 |
| [Agent Keep-Alive](#agent-keep-alive) | Yes | WIN-LAB-1 | 2026-12-01 01:04:22.000 |
| [Agent Errors](#agent-errors) | Partially | WIN-LAB-2 | 2026-11-30 13:55:51 |
| [WmiEventConsumerToFilter](#wmieventconsumertofilter) | Yes | WIN-LAB-2 | 2026-11-30 04:28:25.442 |
| [WmiEventConsumer](#wmieventconsumer) | Partially | WIN-LAB-2 | 2026-11-30 04:28:25.442 |
| [WmiEventFilter](#wmieventfilter) | Partially | WIN-LAB-2 | 2026-11-30 04:28:25.442 |
| [BITS Jobs Activity](#bits-jobs-activity) | Via EventLogs | WIN-LAB-2 | 2026-11-30 11:35:56.489 |
| [Script-Block Activity](#script-block-activity) | Partially | WIN-LAB-1 | 2026-11-30 13:33:30.202 |
| [Win32 API Telemetry](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [Process Call Stacks](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [File Opened](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [File Modification](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [URL](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [JA3/JA3s](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |
| [Driver Modification](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/no-findings.md) | No | — | — |

### Process Creation

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): started notepad.exe |
| Event time (UTC) | 2026-11-30 13:33:27.383 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-Kernel-Process) |
| Table (raw export) | `hunt_process_launch` — [process-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/process-creation.json) |
| Portal query | Search › WIN-LAB-1 › Process launches › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 71 s |
| Observed fields | `image` = `"C:\\Program Files\\WindowsApps\\Microsoft.WindowsNotepad_11.2609.11.0_x64__8wekyb3d8bbwe\\Notepad\\Notepad.exe"`<br>`command_line` = `"\"C:\\Windows\\system32\\notepad.exe\""`<br>`sha256` = `"9e72114b5cc0a587cea8a8336f15b17fe321bd026fb96a12aa6ac4ab6f52065c"`<br>`parent_image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`account` = `"WIN-LAB-1\\labuser"`<br>`extra.source` = `"etw,sysmon"` |
| Rationale | Every start comes from the agent's own kernel trace; Sysmon 1, when installed, is only merged in (source field). |

### Process Termination

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): notepad.exe stopped with Stop-Process |
| Event time (UTC) | 2026-11-30 13:33:29.434 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Process) |
| Table (raw export) | `hunt_event` — [process-termination.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/process-termination.json) |
| Portal query | Search › WIN-LAB-1 › Activity › process_end › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `subject` = `"C:\\Program Files\\WindowsApps\\Microsoft.WindowsNotepad_11.2609.11.0_x64__8wekyb3d8bbwe\\Notepad\\Notepad.exe"`<br>`pid` = `"5032"`<br>`detail.exit_code` = `4294967295`<br>`detail.source` = `"etw"` |
| Rationale | End time and exit code from the agent's trace. |

### Process Access

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Lab activity: powershell.exe opening schtasks.exe |
| Event time (UTC) | 2026-11-30 12:53:08.990 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 10 (read from the Sysmon log) |
| Table (raw export) | `hunt_event` — [process-access.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/process-access.json) |
| Portal query | Search › WIN-LAB-1 › Activity › process_access › window 2026-11-30 12:48 – 13:03 UTC |
| Time to searchable | 56 s |
| Observed fields | `image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail.target_image` = `"C:\\Windows\\system32\\schtasks.exe"`<br>`detail.access` = `"0x1fffff"` |
| Rationale | Read from Sysmon's event log, not collected by the agent itself. |

### Image/Library Loaded

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): notepad.exe start loads its modules |
| Event time (UTC) | 2026-11-30 13:33:27.438 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Process image load) |
| Table (raw export) | `hunt_event` — [image-library-loaded.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/image-library-loaded.json) |
| Portal query | Search › WIN-LAB-1 › Activity › image_load › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 1 s |
| Observed fields | `image` = `"C:\\Program Files\\WindowsApps\\Microsoft.WindowsNotepad_11.2609.11.0_x64__8wekyb3d8bbwe\\Notepad\\Notepad.exe"`<br>`subject` = `"C:\\Program Files\\WindowsApps\\Microsoft.WindowsAppRuntime.2_2.7.0.0_x64__8wekyb3d8bbwe\\Microsoft.UI.Windowing.Core.dll"`<br>`detail.source` = `"etw"` |
| Rationale | From the agent's trace; one record per program and module per day. |

### Remote Thread Creation

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Lab activity during an SSH session (sshd-session.exe creating a thread in another process) |
| Event time (UTC) | 2026-11-29 09:28:39.228 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.145 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 8 |
| Table (raw export) | `hunt_event` — [remote-thread-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/remote-thread-creation.json) |
| Portal query | Search › WIN-LAB-1 › Activity › remote_thread › window 2026-11-29 09:23 – 09:38 UTC |
| Time to searchable | 13 s |
| Observed fields | `image` = `"C:\\Program Files\\OpenSSH\\sshd-session.exe"`<br>`detail.target_image` = `"<unknown process>"` |
| Rationale | Read from Sysmon's event log. |

### Process Tampering Activity

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Routine activity (SecurityHealthHost.exe image change reported by Sysmon) |
| Event time (UTC) | 2026-11-30 01:36:40.568 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.155 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 25 |
| Table (raw export) | `hunt_event` — [process-tampering-activity.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/process-tampering-activity.json) |
| Portal query | Search › WIN-LAB-2 › Activity › process_tampering › window 2026-11-30 01:31 – 01:46 UTC |
| Time to searchable | 93 s |
| Observed fields | `image` = `"C:\\Windows\\System32\\SecurityHealth\\10.0.29680.1000-0\\SecurityHealthHost.exe"`<br>`detail` = `{"tamper_type": "Image is locked for access"}` |
| Rationale | Read from Sysmon's event log. |

### File Creation

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Set-Content %USERPROFILE%\Documents\edrtest\edrtest.ps1 |
| Event time (UTC) | 2026-11-30 13:33:29.440 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-File) |
| Table (raw export) | `hunt_file_written` — [file-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/file-creation.json) |
| Portal query | Search › WIN-LAB-1 › Files written › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `path` = `"C:\\Users\\labuser\\Documents\\edrtest\\edrtest.ps1"`<br>`writer` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`writer_command_line` = `"powershell  -NoProfile -ExecutionPolicy Bypass -File C:\\csq\\edrtest.ps1"`<br>`extra.source` = `"etw,sysmon"`<br>`extra.hash_skipped` = `"deleted"` |
| Rationale | Programs, scripts and archives only (the same kinds Sysmon 11 is usually configured for); other file types are not recorded. No hash here because the test script renamed and deleted the file within a second (extra.hash_skipped = deleted). |

### File Deletion

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Remove-Item edrtest2.ps1 |
| Event time (UTC) | 2026-11-30 13:33:29.455 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-File) |
| Table (raw export) | `hunt_event` — [file-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/file-deletion.json) |
| Portal query | Search › WIN-LAB-1 › Activity › file_delete › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `subject` = `"C:\\Users\\labuser\\Documents\\edrtest\\edrtest2.ps1"`<br>`image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail` = `{"md5": "6c39db45ae760ef1d83eeca1a870877f", "source": "etw,sysmon", "archived": false, "is_executable": true, "target_filename": "C:\\Users\\labuser\\Documents\` |
| Rationale | Kept file types in user and temp folders only. |

### File Renaming

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Rename-Item edrtest.ps1 edrtest2.ps1 |
| Event time (UTC) | 2026-11-30 13:33:30.426 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent reading the NTFS USN change journal |
| Table (raw export) | `hunt_event` — [file-renaming.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/file-renaming.json) |
| Portal query | Search › WIN-LAB-1 › Activity › file_rename › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `subject` = `"C:\\Users\\labuser\\Documents\\edrtest\\edrtest2.ps1"`<br>`detail.old_path` = `"C:\\Users\\labuser\\Documents\\edrtest\\edrtest.ps1"` |
| Rationale | Programs and scripts on the system drive; the journal does not name the process that renamed the file. |

### Local Account Creation

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30: New-LocalUser edrtelem157 |
| Event time (UTC) | 2026-11-30 15:01:24.157 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry on the SAM keys) |
| Table (raw export) | `hunt_event` — [local-account-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/local-account-creation.json) |
| Portal query | Search › WIN-LAB-1 › Activity › account_change › window 2026-11-30 14:56 – 15:11 UTC |
| Time to searchable | 122 s |
| Observed fields | `action` = `"created"`<br>`subject` = `"edrtelem157"`<br>`detail` = `{"source": "etw", "account": "edrtelem157", "by_user": "NT AUTHORITY\\SYSTEM"}` |
| Rationale | Account name read from the SAM Names key; no Security log is read. |

### Local Account Modification

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Same New-LocalUser run (account values written right after creation) |
| Event time (UTC) | 2026-11-30 15:01:24.157 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry on the SAM keys) |
| Table (raw export) | `hunt_event` — [local-account-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/local-account-modification.json) |
| Portal query | Search › WIN-LAB-1 › Activity › account_change › window 2026-11-30 14:56 – 15:11 UTC |
| Time to searchable | 122 s |
| Observed fields | `action` = `"changed"`<br>`subject` = `"rid 1036"`<br>`image` = `"C:\\Windows\\System32\\lsass.exe"`<br>`detail.source` = `"etw"` |
| Rationale | Names the account by RID only; one record per account per hour. |

### Local Account Deletion

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30: Remove-LocalUser edrtelem157 |
| Event time (UTC) | 2026-11-30 15:01:28.489 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry on the SAM keys) |
| Table (raw export) | `hunt_event` — [local-account-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/local-account-deletion.json) |
| Portal query | Search › WIN-LAB-1 › Activity › account_change › window 2026-11-30 14:56 – 15:11 UTC |
| Time to searchable | 118 s |
| Observed fields | `action` = `"deleted"`<br>`subject` = `"edrtelem157"` |
| Rationale | Account name read from the SAM Names key. |

### Account Login

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | SSH logon to the lab VM |
| Event time (UTC) | 2026-11-30 12:53:02.599 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Security Event ID 4624 / OpenSSH log |
| Table (raw export) | `hunt_sign_in` — [account-login.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/account-login.json) |
| Portal query | Search › WIN-LAB-1 › Sign-ins › window 2026-11-30 12:48 – 13:03 UTC |
| Time to searchable | 9 s |
| Observed fields | `operation` = `"logon"`<br>`account` = `"WIN-LAB-1\\labuser"`<br>`process` = `"C:\\Program Files\\OpenSSH\\sshd-session.exe"`<br>`source_address` = `"10.50.0.193"`<br>`event_id` = `4624` |
| Rationale | Read from the Windows event log. |

### Account Logoff

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | User sign-out before a restart of the lab VM |
| Event time (UTC) | 2026-11-30 13:31:35.283 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Security Event ID 4647/4634 |
| Table (raw export) | `hunt_sign_in` — [account-logoff.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/account-logoff.json) |
| Portal query | Search › WIN-LAB-1 › Sign-ins › window 2026-11-30 13:26 – 13:41 UTC |
| Time to searchable | 3 s |
| Observed fields | `operation` = `"logoff"`<br>`account` = `"WIN-LAB-1\\labuser"`<br>`event_id` = `4647` |
| Rationale | Read from the Windows event log. |

### TCP Connection

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Activity on the machine during the scripted test (WerFault.exe to an Internet host on 443) |
| Event time (UTC) | 2026-11-30 13:33:29.530 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Network) |
| Table (raw export) | `hunt_event` — [tcp-connection.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/tcp-connection.json) |
| Portal query | Search › WIN-LAB-1 › Activity › network_connection › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `image` = `"C:\\Windows\\System32\\WerFault.exe"`<br>`detail.remote_ip` = `"172.178.240.163"`<br>`detail.remote_port` = `443`<br>`detail.protocol` = `"tcp"` |
| Rationale | Every program's connections from the agent's trace; one record per program, peer and port per hour. |

### UDP Connection

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): nslookup example.org 8.8.8.8 |
| Event time (UTC) | 2026-11-30 13:33:32.903 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Network UDP sends) |
| Table (raw export) | `hunt_event` — [udp-connection.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/udp-connection.json) |
| Portal query | Search › WIN-LAB-1 › Activity › network_connection › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 66 s |
| Observed fields | `image` = `"C:\\Windows\\System32\\nslookup.exe"`<br>`detail.remote_ip` = `"8.8.8.8"`<br>`detail.remote_port` = `53`<br>`detail.protocol` = `"udp"` |
| Rationale | One record per program, peer and service port per hour. |

### DNS Query

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Resolve-DnsName example.org |
| Event time (UTC) | 2026-11-30 13:33:32.843 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-DNS-Client) |
| Table (raw export) | `hunt_event` — [dns-query.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/dns-query.json) |
| Portal query | Search › WIN-LAB-1 › Activity › dns_query › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 66 s |
| Observed fields | `subject` = `"example.org"`<br>`image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail` = `{"source": "etw", "status": 0, "query_name": "example.org", "query_type": "A"}` |
| Rationale | Query name, answers and the asking program. |

### File Downloaded

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30: downloaded 7zr.exe with Microsoft Edge |
| Event time (UTC) | 2026-11-30 15:01:06.101 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent change-journal reader + Zone.Identifier stream |
| Table (raw export) | `hunt_file_written` — [file-downloaded.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/file-downloaded.json) |
| Portal query | Search › WIN-LAB-1 › Files written › window 2026-11-30 14:56 – 15:11 UTC |
| Time to searchable | 140 s |
| Observed fields | `path` = `"C:\\Users\\labuser\\Downloads\\7zr.exe"`<br>`sha256` = `"256feca8e274e5da655e2a284fabafd9f554365eb164862089dacd4e8276d282"`<br>`size` = `602624`<br>`zone_id` = `"3"`<br>`origin_url` = `"https://www.7-zip.org/a/7zr.exe"`<br>`extra.source` = `"etw"` |
| Rationale | A browser download becomes a written-file record with SHA-256, size, the Mark-of-the-Web zone and the source URL (the referrer too when the browser stores one; Edge did not for this file). |

### MD5

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 13:33:27.383 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon hashes (agent computes MD5 only for launches Sysmon did not see) |
| Table (raw export) | `hunt_process_launch` — [md5.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/md5.json) |
| Portal query | Search › WIN-LAB-1 › Process launches › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 71 s |
| Observed fields | `md5` = `"a30943e4ae325e084793e580a6ed0552"`<br>`extra.source` = `"etw,sysmon"` |
| Rationale | On this machine the MD5 came with the Sysmon record, so graded from the log. |

### SHA

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 13:33:27.383 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent |
| Table (raw export) | `hunt_process_launch` — [sha.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/sha.json) |
| Portal query | Search › WIN-LAB-1 › Process launches › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 71 s |
| Observed fields | `sha256` = `"9e72114b5cc0a587cea8a8336f15b17fe321bd026fb96a12aa6ac4ab6f52065c"` |
| Rationale | SHA-256 is computed by the agent for every launch and written file. |

### IMPHASH

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Same launch as Process Creation |
| Event time (UTC) | 2026-11-30 13:33:27.383 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon hashes |
| Table (raw export) | `hunt_process_launch` — [imphash.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/imphash.json) |
| Portal query | Search › WIN-LAB-1 › Process launches › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 71 s |
| Observed fields | `imphash` = `"291277373f6983ee05fff2d2e7fd7868"` |
| Rationale | As MD5. |

### Key/Value Creation

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): New-Item / New-ItemProperty HKCU\Software\EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:29.458 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry) |
| Table (raw export) | `hunt_event` — [key-value-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/key-value-creation.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `action` = `"create"`<br>`subject` = `"HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest"`<br>`image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail` = `{"key": "HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest", "source": "etw"}` |
| Rationale | Every key; one record per program, key and value per hour. |

### Key/Value Modification

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Set-ItemProperty on the same value |
| Event time (UTC) | 2026-11-30 13:33:29.463 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry) |
| Table (raw export) | `hunt_event` — [key-value-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/key-value-modification.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `action` = `"set"`<br>`subject` = `"HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest\\Value"`<br>`image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail` = `{"key": "HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest", "source": "etw", "value_name": "Value"}` |
| Rationale | Every key; one record per program, key and value per hour. |

### Key/Value Deletion

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Remove-Item on the key |
| Event time (UTC) | 2026-11-30 13:33:29.464 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry) |
| Table (raw export) | `hunt_event` — [key-value-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/key-value-deletion.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `action` = `"delete"`<br>`subject` = `"HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest"`<br>`image` = `"C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"`<br>`detail` = `{"key": "HKU\\S-1-5-21-<machine>-1002\\Software\\EdrTelemetryTest", "source": "etw"}` |
| Rationale | Every key; one record per program, key and value per hour. |

### Scheduled Task Creation

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Register-ScheduledTask EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:30.002 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent persistence inventory + Kernel-Registry (TaskCache) |
| Table (raw export) | `hunt_event` — [scheduled-task-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/scheduled-task-creation.json) |
| Portal query | Search › WIN-LAB-1 › Activity › persistence_change › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `action` = `"added"`<br>`subject` = `"EdrTelemetryTest"`<br>`detail` = `{"name": "EdrTelemetryTest", "path": "C:\\Windows\\System32\\Tasks\\EdrTelemetryTest", "type": "scheduled_task", "account": "NT AUTHORITY\\SYSTEM", "by_image": ` |
| Rationale | Task added, with its action. |

### Scheduled Task Modification

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Set-ScheduledTask EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:30.001 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry on TaskCache) |
| Table (raw export) | `hunt_event` — [scheduled-task-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/scheduled-task-modification.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 69 s |
| Observed fields | `action` = `"set"`<br>`subject` = `"HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Schedule\\TaskCache\\Tree\\EdrTelemetryTest\\Id"`<br>`image` = `"C:\\Windows\\System32\\svchost.exe"` |
| Rationale | Seen as the task's TaskCache values changing. |

### Scheduled Task Deletion

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): Unregister-ScheduledTask EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:30.603 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry on TaskCache) + inventory |
| Table (raw export) | `hunt_event` — [scheduled-task-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/scheduled-task-deletion.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `action` = `"delete"`<br>`subject` = `"HKLM\\SOFTWARE\\Microsoft\\Windows NT\\CurrentVersion\\Schedule\\TaskCache\\Tree\\EdrTelemetryTest"`<br>`image` = `"C:\\Windows\\System32\\svchost.exe"` |
| Rationale | The TaskCache key delete is recorded at once; the inventory also records the removal. |

### Service Creation

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): sc.exe create EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:30.612 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent persistence inventory + Kernel-Registry |
| Table (raw export) | `hunt_event` — [service-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/service-creation.json) |
| Portal query | Search › WIN-LAB-1 › Activity › persistence_change › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `action` = `"added"`<br>`subject` = `"EdrTelemetryTest"`<br>`detail` = `{"name": "EdrTelemetryTest", "path": "C:\\Windows\\System32\\cmd.exe", "type": "service", "account": "LocalSystem", "signature_status": "unsigned"}` |
| Rationale | Service added with its ImagePath. |

### Service Modification

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): sc.exe config EdrTelemetryTest start= disabled |
| Event time (UTC) | 2026-11-30 13:33:30.612 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry) |
| Table (raw export) | `hunt_event` — [service-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/service-modification.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `action` = `"set"`<br>`subject` = `"HKLM\\System\\CurrentControlSet\\Services\\EdrTelemetryTest\\Start"`<br>`image` = `"C:\\Windows\\system32\\services.exe"` |
| Rationale | Seen as the service key's values changing, not as a named service event. |

### Service Deletion

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): sc.exe delete EdrTelemetryTest |
| Event time (UTC) | 2026-11-30 13:33:30.727 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Registry) |
| Table (raw export) | `hunt_event` — [service-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/service-deletion.json) |
| Portal query | Search › WIN-LAB-1 › Activity › registry › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `action` = `"delete"`<br>`subject` = `"HKLM\\System\\CurrentControlSet\\Services\\EdrTelemetryTest"`<br>`image` = `"C:\\Windows\\System32\\services.exe"` |
| Rationale | The service key delete. |

### Driver Loaded

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Lab test run: filetrace.sys loaded |
| Event time (UTC) | 2026-11-30 04:28:17.937 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Process image loads into System) |
| Table (raw export) | `hunt_event` — [driver-loaded.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/driver-loaded.json) |
| Portal query | Search › WIN-LAB-2 › Activity › driver_load › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 139 s |
| Observed fields | `action` = `"loaded"`<br>`subject` = `"C:\\Windows\\System32\\drivers\\filetrace.sys"`<br>`sha256` = `"68eb0d4eab9633988d8e2253865b8e42d7e3e8aeda3fe1d3da17e91f6f6339bf"` |
| Rationale | With SHA-256 from the agent. |

### Driver Unloaded

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same test: filetrace.sys unloaded |
| Event time (UTC) | 2026-11-30 04:28:23.208 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Kernel-Process) |
| Table (raw export) | `hunt_event` — [driver-unloaded.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/driver-unloaded.json) |
| Portal query | Search › WIN-LAB-2 › Activity › driver_load › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 134 s |
| Observed fields | `action` = `"unloaded"`<br>`subject` = `"C:\\WINDOWS\\system32\\drivers\\filetrace.sys"` |
| Rationale | Unload recorded as action=unloaded. |

### Virtual Disk Mount

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Lab test run: Mount-DiskImage on a .vhdx file |
| Event time (UTC) | 2026-11-30 04:28:25.079 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-VHDMP) |
| Table (raw export) | `hunt_event` — [virtual-disk-mount.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/virtual-disk-mount.json) |
| Portal query | Search › WIN-LAB-2 › Activity › disk_mount › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 132 s |
| Observed fields | `action` = `"mounted"`<br>`subject` = `"C:\\build\\probe1130.vhdx"`<br>`detail` = `{"path": "C:\\build\\probe1130.vhdx", "source": "etw,sysmon", "image_type": "vhdx", "disk_number": 1}` |
| Rationale | Mount and unmount. |

### USB Device Mount

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | USB stick plugged in |
| Event time (UTC) | 2026-11-28 06:36:28.416 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.141 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent WMI device watcher |
| Table (raw export) | `hunt_event` — [usb-device-mount.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/usb-device-mount.json) |
| Portal query | Search › WIN-LAB-2 › Activity › usb › window 2026-11-28 06:31 – 06:46 UTC |
| Time to searchable | 437 s |
| Observed fields | `action` = `"connected"`<br>`subject` = `"SANDISK 3.2GEN1"`<br>`detail` = `{"name": "SANDISK 3.2GEN1", "serial": "<redacted>", "vendor": "USB", "device_id": "USBSTOR\\DISK&VEN__USB&PROD__SANDISK_3.2GEN1&REV_1.00\\<serial>&0"}` |
| Rationale | Device name and ids. |

### USB Device Unmount

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Same USB stick removed |
| Event time (UTC) | 2026-11-28 06:45:20.389 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.141 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent WMI device watcher |
| Table (raw export) | `hunt_event` — [usb-device-unmount.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/usb-device-unmount.json) |
| Portal query | Search › WIN-LAB-2 › Activity › usb › window 2026-11-28 06:40 – 06:55 UTC |
| Time to searchable | 1848 s |
| Observed fields | `action` = `"removed"`<br>`subject` = `"SANDISK 3.2GEN1"`<br>`detail` = `{"name": "SANDISK 3.2GEN1", "serial": "<redacted>", "vendor": "USB", "device_id": "USBSTOR\\DISK&VEN__USB&PROD__SANDISK_3.2GEN1&REV_1.00\\<serial>&0"}` |
| Rationale | Removal recorded as action=removed. (Was proposed as No in the first PR revision; this record shows it.) |

### Group Policy Modification

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Lab test run (local policy change) |
| Event time (UTC) | 2026-11-27 13:42:57.104 |
| Endpoint | WIN-LAB-3 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.137 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent file watch on local policy files + System log for domain policy |
| Table (raw export) | `hunt_event` — [group-policy-modification.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/group-policy-modification.json) |
| Portal query | Search › WIN-LAB-3 › Activity › gpo_change › window 2026-11-27 13:37 – 13:52 UTC |
| Time to searchable | 631 s |
| Observed fields | `subject` = `"local_policy_file all"`<br>`body` = `"C:\\Windows\\system32\\GroupPolicy\\gpt.ini"`<br>`detail.source` = `"local_policy_file"` |
| Rationale | Local policy file changes and domain policy applied; not every policy setting is named. |

### Volume Shadow Copy Deletion

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Lab test run: vssadmin delete shadows |
| Event time (UTC) | 2026-11-27 15:20:12.119 |
| Endpoint | WIN-LAB-3 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.138 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 1 command line |
| Table (raw export) | `hunt_event` — [volume-shadow-copy-deletion.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/volume-shadow-copy-deletion.json) |
| Portal query | Search › WIN-LAB-3 › Activity › vss_delete › window 2026-11-27 15:15 – 15:30 UTC |
| Time to searchable | 1743 s |
| Observed fields | `subject` = `"C:\\Windows\\System32\\vssadmin.exe"`<br>`image` = `"C:\\Windows\\System32\\vssadmin.exe"`<br>`detail` = `{"method": "vssadmin", "parent_image": "C:\\Windows\\System32\\cmd.exe"}` |
| Rationale | Recognised from Sysmon's process records. |

### Pipe Creation

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Routine activity (a .NET diagnostics pipe) |
| Event time (UTC) | 2026-11-30 12:13:01.565 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 17 |
| Table (raw export) | `hunt_event` — [pipe-creation.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/pipe-creation.json) |
| Portal query | Search › WIN-LAB-2 › Activity › named_pipe › window 2026-11-30 12:08 – 12:23 UTC |
| Time to searchable | 133 s |
| Observed fields | `action` = `"create"`<br>`subject` = `"\\dotnet-diagnostic-20176"`<br>`image` = `"C:\\ProgramData\\AIShieldNet\\protected\\svc-64b7d364c105.exe"` |
| Rationale | Read from Sysmon's event log. |

### Pipe Connection

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Routine activity (Windows Search connecting to a pipe) |
| Event time (UTC) | 2026-11-30 10:10:39.423 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Sysmon Event ID 18 |
| Table (raw export) | `hunt_event` — [pipe-connection.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/pipe-connection.json) |
| Portal query | Search › WIN-LAB-2 › Activity › named_pipe › window 2026-11-30 10:05 – 10:20 UTC |
| Time to searchable | 67 s |
| Observed fields | `action` = `"connect"`<br>`subject` = `"\\MsFteWds"`<br>`image` = `"C:\\WINDOWS\\SystemApps\\MicrosoftWindows.Client.CBS_cw5n1h2txyewy\\SearchHost.exe"` |
| Rationale | Read from Sysmon's event log. |

### Agent Start

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Agent self-update 2.2.156 → 2.2.157 |
| Event time (UTC) | 2026-11-30 14:39:40 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent lifecycle report to the server |
| Table (raw export) | `endpoint_lifecycle_event` — [agent-start.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-start.json) |
| Portal query | Search › WIN-LAB-1 › Endpoint › Agent events › window 2026-11-30 14:34 – 14:49 UTC |
| Time to searchable | n/a |
| Observed fields | `event` = `"update"`<br>`reason` = `"done"`<br>`detail` = `"2.2.156 -> 2.2.157"`<br>`occurred_at` = `"2026-11-30T14:39:40+00:00"` |
| Rationale | Starts after updates and restarts are reported; a cold boot start is not a separate record. |

### Agent Stop

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Same self-update (agent stops before replacing itself) |
| Event time (UTC) | 2026-11-30 14:39:34 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent lifecycle report to the server |
| Table (raw export) | `endpoint_lifecycle_event` — [agent-stop.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-stop.json) |
| Portal query | Search › WIN-LAB-1 › Endpoint › Agent events › window 2026-11-30 14:34 – 14:49 UTC |
| Time to searchable | n/a |
| Observed fields | `event` = `"update"`<br>`reason` = `"started"`<br>`detail` = `"2.2.156 -> 2.2.157"`<br>`occurred_at` = `"2026-11-30T14:39:34+00:00"` |
| Rationale | Planned stops (update, token-approved maintenance, shutdown) are reported. |

### Agent Install

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Reinstall on WIN-LAB-2 on 2026-11-30 after the uninstall below |
| Event time (UTC) | 2026-11-30 15:00:14.127 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Server enrolment record |
| Table (raw export) | `installation_token_endpoint` — [agent-install.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-install.json) |
| Portal query | Search › WIN-LAB-2 › Endpoint list (enrolment) › window 2026-11-30 14:55 – 15:10 UTC |
| Time to searchable | n/a |
| Observed fields | `first_used_at` = `"2026-07-27 14:53:50.262"`<br>`last_used_at` = `"2026-11-30 15:00:14.127"` |
| Rationale | Every install enrols with an installation token; first and last use are kept per machine. |

### Agent Uninstall

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Uninstall on WIN-LAB-2 with a maintenance token, 2026-11-30 |
| Event time (UTC) | 2026-11-30 13:55:51 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent lifecycle report (tamper protection) |
| Table (raw export) | `endpoint_lifecycle_event` — [agent-uninstall.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-uninstall.json) |
| Portal query | Search › WIN-LAB-2 › Endpoint › Agent events › window 2026-11-30 13:50 – 14:05 UTC |
| Time to searchable | n/a |
| Observed fields | `event` = `"tamper"`<br>`reason` = `"token-accepted"`<br>`detail` = `"action=uninstall jti=<redacted> exp=<redacted>"` |
| Rationale | Uninstall needs a signed maintenance token; the accepted token and the maintenance stop are reported. An uninstall that kills the agent first is reported only as tampering. |

### Agent Keep-Alive

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Continuous |
| Event time (UTC) | 2026-12-01 01:04:22.000 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.157 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent presence ping |
| Table (raw export) | `endpoint` — [agent-keep-alive.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-keep-alive.json) |
| Portal query | Search › WIN-LAB-1 › Endpoint list (last seen) › window 2026-12-01 00:59 – 01:14 UTC |
| Time to searchable | n/a |
| Observed fields | `last_seen` = `"2026-12-01 01:04:22.000"` |
| Rationale | Presence every few minutes. |

### Agent Errors

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Tamper and update failures |
| Event time (UTC) | 2026-11-30 13:55:51 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent lifecycle report |
| Table (raw export) | `endpoint_lifecycle_event` — [agent-errors.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/agent-errors.json) |
| Portal query | Search › WIN-LAB-2 › Endpoint › Agent events › window 2026-11-30 13:50 – 14:05 UTC |
| Time to searchable | n/a |
| Observed fields | `event` = `"tamper"`<br>`reason` = `"token-accepted"`<br>`detail` = `"action=uninstall jti=<redacted> exp=<redacted>"` |
| Rationale | Tamper, update-failed and service-killed records; not every internal error. |

### WmiEventConsumerToFilter

| | |
|---|---|
| Proposed status | **Yes** |
| Test / action | Lab test run: permanent WMI subscription (filter, CommandLineEventConsumer, binding) |
| Event time (UTC) | 2026-11-30 04:28:25.442 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-WMI-Activity 5861) |
| Table (raw export) | `hunt_event` — [wmieventconsumertofilter.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/wmieventconsumertofilter.json) |
| Portal query | Search › WIN-LAB-2 › Activity › wmi_event › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 131 s |
| Observed fields | `subject` = `"CommandLineEventConsumer=\"ClaudeProbe1130\""`<br>`detail` = `{"filter": "ClaudeProbe1130", "source": "etw", "consumer": "CommandLineEventConsumer=\"ClaudeProbe1130\"", "wmi_kind": "binding", "event_namespace": "//./root/s` |
| Rationale | Binding recorded with the filter query and consumer. |

### WmiEventConsumer

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Lab test run: permanent WMI subscription (filter, CommandLineEventConsumer, binding) |
| Event time (UTC) | 2026-11-30 04:28:25.442 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-WMI-Activity 5861) |
| Table (raw export) | `hunt_event` — [wmieventconsumer.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/wmieventconsumer.json) |
| Portal query | Search › WIN-LAB-2 › Activity › wmi_event › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 131 s |
| Observed fields | `subject` = `"CommandLineEventConsumer=\"ClaudeProbe1130\""`<br>`detail` = `{"filter": "ClaudeProbe1130", "source": "etw", "consumer": "CommandLineEventConsumer=\"ClaudeProbe1130\"", "wmi_kind": "binding", "event_namespace": "//./root/s` |
| Rationale | The binding names the filter and the consumer; filter and consumer are not separate records. |

### WmiEventFilter

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Lab test run: permanent WMI subscription (filter, CommandLineEventConsumer, binding) |
| Event time (UTC) | 2026-11-30 04:28:25.442 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-WMI-Activity 5861) |
| Table (raw export) | `hunt_event` — [wmieventfilter.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/wmieventfilter.json) |
| Portal query | Search › WIN-LAB-2 › Activity › wmi_event › window 2026-11-30 04:23 – 04:38 UTC |
| Time to searchable | 131 s |
| Observed fields | `subject` = `"CommandLineEventConsumer=\"ClaudeProbe1130\""`<br>`detail` = `{"filter": "ClaudeProbe1130", "source": "etw", "consumer": "CommandLineEventConsumer=\"ClaudeProbe1130\"", "wmi_kind": "binding", "event_namespace": "//./root/s` |
| Rationale | The binding names the filter and the consumer; filter and consumer are not separate records. |

### BITS Jobs Activity

| | |
|---|---|
| Proposed status | **Via EventLogs** |
| Test / action | Routine activity (OneDrive updater BITS job) |
| Event time (UTC) | 2026-11-30 11:35:56.489 |
| Endpoint | WIN-LAB-2 — Windows 11 Home 25H2, 10.0.26200 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Microsoft-Windows-Bits-Client log |
| Table (raw export) | `hunt_event` — [bits-jobs-activity.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/bits-jobs-activity.json) |
| Portal query | Search › WIN-LAB-2 › Activity › bits_job › window 2026-11-30 11:30 – 11:45 UTC |
| Time to searchable | 84 s |
| Observed fields | `subject` = `"PreSignInSettingsConfigJSON"`<br>`detail` = `{"name": "PreSignInSettingsConfigJSON", "job_id": "3105cd73-bd82-4e67-af63-733185f96671"}` |
| Rationale | Read from the Windows event log. |

### Script-Block Activity

| | |
|---|---|
| Proposed status | **Partially** |
| Test / action | Scripted test on 2026-11-30 (PowerShell over SSH): the test script itself |
| Event time (UTC) | 2026-11-30 13:33:30.202 |
| Endpoint | WIN-LAB-1 — Windows 11 Pro 23H2, 10.0.22631 |
| Agent build at that time | 2.2.156 |
| Policy | Default policy, Threat Hunting on |
| Event source | Agent ETW session (Microsoft-Windows-PowerShell 4104) |
| Table (raw export) | `hunt_event` — [script-block-activity.json](https://github.com/Prosfinity/edr-telemetry-evidence/blob/main/windows/raw/script-block-activity.json) |
| Portal query | Search › WIN-LAB-1 › Activity › script_block › window 2026-11-30 13:28 – 13:43 UTC |
| Time to searchable | 68 s |
| Observed fields | `subject` = `"d7498679e2bc456d7fda6499ade136d56d6a4d4ec3204532301f2ba2cf17adb5"`<br>`body` = `"\r\n#requires -version 3.0\r\n\r\ntry { Microsoft.PowerShell.Core\\Set-StrictMode -Off } catch { }\r\n\r\n$script:MyModule = $MyInvocation.MyCommand.ScriptBloc`<br>`detail.source` = `"etw,sysmon"` |
| Rationale | Only the blocks Windows marks as suspicious (Warning level) are kept. |
