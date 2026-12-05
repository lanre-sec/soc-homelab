## SIEM & Log Monitoring (`Wazuh`)

### Role & Placement
- **Host:** Wazuh Manager (`wazuh-manager`, `192.168.30.10` in the `SOC` subnet) collecting logs from agents across segmented lab zones (such as `proxy` at `192.168.20.50` in `DMZ`) via `pfSense` (`192.168.30.1`)
- **Isolation & Containment:** Runs on isolated VirtualBox internal/NAT lab networking behind `pfSense` (no bridged adapter to the host router; shared folders, clipboard, and drag-and-drop disabled) and is halted when not actively needed to conserve host RAM

### Configuration Summary
- **Agent Connectivity:** `wazuh-agent` on `proxy` configured to connect to `wazuh-manager` (`192.168.30.10`) over TCP port `1514`
- **Return Routing & Time Sync:** Persistent Netplan routes (`/etc/netplan/60-lab-routes.yaml`) on `wazuh-manager` route traffic to `192.168.10.0/24`, `192.168.20.0/24`, and `192.168.50.0/24` through `pfSense` (`192.168.30.1`) rather than NAT (`10.0.2.2`), with `systemd-timesyncd` synced to `192.168.30.1` in `Africa/Lagos` (`WAT`)
- **Log Ingestion:** Added `/var/log/auth.log` (`syslog`) to `/var/ossec/etc/ossec.conf` on `proxy` to monitor authentication events (forwarding additional Nginx and ModSecurity web logs to Wazuh is noted as a next step)

### Verification & Proof
- **Service, Route & Agent Persistence:** Verified after rebooting `wazuh-manager` and `proxy` that routes go via `192.168.30.1`, `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, and `filebeat` are active, and `proxy` (`ID: 001`) shows `Active` in `agent_control -l`
- **Log Collector & Auth Test:** Confirmed `wazuh-agent` is active on `proxy`, `wazuh-logcollector` is analyzing `/var/log/auth.log`, and an SSH test as `wazuhtest` was rejected (`Permission denied (publickey)`) to generate an authentication log event
- **Screenshots:**
 ![Wazuh Services, Route, and Active Proxy Agent](../screenshots/wazuh-services-agent-active.png)
![Wazuh Agent Auth Log Collection and SSH Test on Proxy](../screenshots/wazuh-proxy-alert.png)
![Wazuh Manager Time Sync via pfSense NTP](../screenshots/wazuh-time.png)

### Troubleshooting & Fixes
- **Asymmetric return path & port `1514` disconnect:** `proxy` could reach `192.168.30.10:1514`, but `wazuh-manager` initially sent replies out via NAT (`10.0.2.2`), keeping the agent disconnected; added persistent static routes via `192.168.30.1` and verified persistence across reboots.
- **Missing `auth.log` monitoring:** The agent was connected, but `/var/log/auth.log` was not yet configured in `ossec.conf`; added the `<localfile>` entry, restarted `wazuh-agent`, and verified `/var/log/auth.log` collection with a `wazuhtest` SSH test.