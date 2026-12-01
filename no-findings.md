# Rows proposed as No — what was searched

The agent's records live in these tables: `hunt_event` (Activity: every event kind below), `hunt_process_launch`, `hunt_file_written`, `hunt_sign_in`, `endpoint_network_activity`, `endpoint_lifecycle_event` and the security posture report. The kind list below is every `hunt_event` kind received from **all lab endpoints** of that OS in the 7 days before 2026-12-01 01:20 UTC (by received time); a sub-category with no matching kind there and no column in the other tables is not collected. Targeted queries for each No row follow.

## Windows (WIN-LAB-1, WIN-LAB-2, WIN-LAB-3; agent 2.2.137–2.2.157)

`hunt_event` kinds in that window (count): account_change (26), agent_status (78), bits_job (285), disk_mount (4), dns_query (2319), driver_load (22), file_delete (25314), file_rename (5833), gpo_change (1), image_load (28874), named_pipe (399), network_connection (2746), persistence_change (179), process_access (643), process_end (75495), process_tampering (25), registry (40497), remote_thread (2), script_block (1460), usb (2), vss_delete (2), wmi_activity (1517), wmi_event (13)

Targeted queries:

- `hunt_event` where kind matches `%url%|%http%|%ja3%|%tls%|%api%|%stack%|%open%|%modif%` → **0** rows
- File Modification test, WIN-LAB-1 (2.2.157): `Set-Content C:\Users\Public\edrmod.ps1` (create), then `Add-Content` at 2026-12-01 01:28:06.698 UTC and `Set-Content` overwrite at 01:28:08.714 UTC. Window 01:27:30–01:40:00 UTC: `hunt_event` rows mentioning `edrmod` → **0**; `hunt_file_written` → 1 row(s): 2026-12-01 01:28:01.509 C:\Users\Public\edrmod.ps1 (the creation only)
- `hunt_event` kind=driver_load with action other than loaded/unloaded → **0** rows

| Sub-Category | Status | Why / test |
|---|---|---|
| Win32 API Telemetry | No | No API-call hooking or ETW Threat-Intelligence provider; no record kind exists. |
| Process Call Stacks | No | Stacks are not captured with any record. |
| File Opened | No | File opens are not recorded. |
| File Modification | No | Writes to an existing file are not recorded; only the creation is (test above). |
| URL | No | Only DNS names and connections are recorded; full URLs are not (except the source URL of a downloaded file, which is graded under File Downloaded). |
| JA3/JA3s | No | TLS fingerprints are not computed. |
| Driver Modification | No | Only driver load/unload are recorded. |

## Linux (LIN-ROCKY10-ARM, LIN-ROCKY10-X64, LIN-DEBIAN12, LIN-DEBIAN13, LIN-ALMA9; agent 0.9.166–0.9.175)

`hunt_event` kinds in that window (count): account_change (93), agent_status (4), bpf_load (5), dns_query (1218), driver_load (14), file_delete (3639), memfd_create (20), persistence_change (292), process_access (10), process_end (8127), process_tampering (6), script_block (561)

Targeted queries:

- `hunt_event` kind in (image_load, module_load) on any Linux endpoint → **0** rows
- `endpoint_lifecycle_event` event in (started, start, update) on any Linux endpoint → **0** rows

| Sub-Category | Status | Why / test |
|---|---|---|
| Image Load | No | Shared-library loads are not recorded. |
| Raw Access Read | No | Raw block-device reads are not recorded. |
| Agent Start | No | Agent start is not a separate record on Linux (only stops, see Agent Stop). |
