# Windows: Sysmon Setup

Sysmon (System Monitor, part of Microsoft Sysinternals) writes detailed endpoint telemetry to the Windows Event Log: process creation with command lines and hashes, network connections, file creation, registry changes and more.

## Steps to reproduce

1. Download Sysmon from Microsoft Sysinternals and extract it, e.g. to `C:\Tools\Sysmon`.
2. Download a community configuration file, for example the SwiftOnSecurity `sysmonconfig-export.xml`, which filters out common noise.
3. Open PowerShell **as Administrator** and install Sysmon with the configuration:

   ```powershell
   cd C:\Tools\Sysmon
   .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```

4. Check that the service is running:

   ```powershell
   Get-Service Sysmon64
   ```

5. Confirm events are being written: open **Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational**. Opening a program (e.g. `notepad.exe`) should create an **Event ID 1 (Process Create)** entry.

## Useful Sysmon event IDs

| Event ID | Meaning |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image (DLL) loaded |
| 11 | File created |
| 13 | Registry value set |
| 22 | DNS query |

Next step: [forward the logs to Splunk](windows-log-forwarding.md).

> All steps were performed in an isolated lab environment.
