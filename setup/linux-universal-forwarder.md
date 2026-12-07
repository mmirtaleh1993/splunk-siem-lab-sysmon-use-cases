# Linux: Forwarding /var/log to Splunk

## 1. Prepare Splunk (indexer)

1. **Settings → Indexes → New Index**: create an index for Linux data, e.g. `linux`.
2. Make sure receiving on port **9997** is enabled (**Settings → Forwarding and receiving**).

## 2. Install the Universal Forwarder (Debian / Ubuntu)

```bash
sudo dpkg -i splunkforwarder-<version>-linux-amd64.deb
sudo /opt/splunkforwarder/bin/splunk start --accept-license
```

## 3. Point it at Splunk and monitor the logs

```bash
sudo /opt/splunkforwarder/bin/splunk add forward-server <SPLUNK_SERVER_IP>:9997
sudo /opt/splunkforwarder/bin/splunk add monitor /var/log -index linux
sudo /opt/splunkforwarder/bin/splunk enable boot-start
```

## 4. Verify in Splunk

```spl
index=linux | stats count by host source
```

To create test data for the failed-login search, try a few wrong SSH passwords against the Linux host from another lab machine and look for `Failed password` lines in `/var/log/auth.log`.

> All steps were performed in an isolated lab environment.
