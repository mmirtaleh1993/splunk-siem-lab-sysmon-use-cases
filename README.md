# Splunk SIEM Lab: Sysmon, Log Forwarding and Detection Use Cases

A home SIEM lab that collects logs from Windows and Linux endpoints into **Splunk** for central monitoring, and uses SPL searches to detect suspicious activity.

Sysmon is installed on the Windows endpoints for detailed process and network telemetry. Linux system logs are forwarded with the Splunk Universal Forwarder.

## Lab environment

| Component | Role |
|---|---|
| Splunk Enterprise (Splunk Web) | SIEM: indexing, searching, dashboards |
| Windows endpoints | Windows Event Logs (Security, System) and Sysmon telemetry |
| Linux endpoint | `/var/log` forwarded with the Splunk Universal Forwarder |

```text
Windows + Sysmon ──┐
                   ├──► Universal Forwarder ──► Splunk (port 9997) ──► Searches / Dashboards
Linux /var/log  ───┘
```

## What I implemented

### Log collection

- Installed and validated Sysmon on Windows ([setup notes](setup/windows-sysmon-setup.md))
- Forwarded Windows Event Logs and Sysmon logs to Splunk ([setup notes](setup/windows-log-forwarding.md))
- Forwarded Linux `/var/log` to Splunk with the Universal Forwarder ([setup notes](setup/linux-universal-forwarder.md))

### Detection use cases

| # | Use case | Data source | Search |
|---|---|---|---|
| 1 | New user created or added to a privileged group (Administrators, Domain Admins, …) | Windows Security log: Event IDs 4720, 4732, 4728, 4756 | [usecase1-admin-user-creation.spl](searches/usecase1-admin-user-creation.spl) |
| 2 | Repeated failed Windows logons from one source IP (possible brute force) | Windows Security log: Event ID 4625 | [usecase2-failed-logons-4625.spl](searches/usecase2-failed-logons-4625.spl) |
| 3a | Linux log ingestion monitoring (is data arriving from each host?) | `/var/log/*`, syslog | [usecase3-linux-log-monitoring.spl](searches/usecase3-linux-log-monitoring.spl) |
| 3b | Failed SSH / PAM logins on Linux per source IP | `/var/log/auth.log`, `/var/log/secure` | [usecase3-linux-failed-auth.spl](searches/usecase3-linux-failed-auth.spl) |

The failed-login searches group events into **5-minute windows**, alert at **5 or more** failures from the same IP, and assign a severity (**Low** below 10, **Medium** from 10, **High** from 20).

### Using the searches

The searches use placeholders. Replace them with the values from your own Splunk instance:

- `<WINDOWS_INDEX>`, `<LINUX_INDEX>`: your index names (e.g. `windows`, `linux`)
- `<WINDOWS_SECURITY_SOURCETYPE>`: e.g. `WinEventLog:Security` or `XmlWinEventLog:Security`

Field names such as `Account_Name` or `Source_Network_Address` depend on the Splunk Add-on for Windows; adjust them if your field names differ.

## Repository structure

```text
searches/       SPL queries, one file per use case
setup/          step-by-step setup notes for Sysmon and the forwarders
screenshots/    lab evidence (search results and dashboards)
```

## Next improvements

- Normalise the data to the Splunk Common Information Model (CIM) and correlate across sources
- Turn the searches into scheduled alerts with actions (email / webhook) and document tuning
- Map each use case to MITRE ATT&CK (e.g. T1136 Create Account, T1110 Brute Force)

## Disclaimer

All testing was performed in an isolated lab environment for educational and defensive security purposes only.
