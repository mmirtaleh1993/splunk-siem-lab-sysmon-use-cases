# Windows: Forwarding Event Logs and Sysmon to Splunk

## 1. Prepare Splunk (indexer)

1. **Settings → Indexes → New Index**: create an index for Windows data, e.g. `windows`.
2. **Settings → Forwarding and receiving → Configure receiving**: add port **9997**.

## 2. Install the Splunk Universal Forwarder on Windows

1. Download the Universal Forwarder MSI from splunk.com and run it.
2. During setup, set the **receiving indexer** to `<SPLUNK_SERVER_IP>:9997`.

## 3. Configure inputs

Create or edit `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`:

```ini
[WinEventLog://Security]
disabled = 0
index = windows

[WinEventLog://System]
disabled = 0
index = windows

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = 0
renderXml = true
index = windows
```

Restart the forwarder (PowerShell as Administrator):

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" restart
```

## 4. Verify in Splunk

```spl
index=windows | stats count by host sourcetype
```

Security events (e.g. 4625, 4720) and Sysmon events should appear within a minute or two.

> All steps were performed in an isolated lab environment.
