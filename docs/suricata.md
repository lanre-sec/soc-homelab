## Intrusion Detection / Prevention (`Suricata`)

### Role & Placement
- **Host:** `pfSense` (`Services > Suricata`)
- **Monitored Interface:** `WAN` (`em0`) — inspects inbound external traffic originating from the `WAN` attacker zone before it crosses into internal segments (optimized to avoid unnecessary RAM overhead on internal interfaces)
- **Rulesets:** Emerging Threats Open (`ET Open`, including `emerging-scan.rules`) plus custom detection rules
- **Telemetry:** Alerts logged locally on `pfSense` (`Services > Suricata > Alerts`)

### Configuration Summary
- **Mode:** IDS (`Blocking Mode: DISABLED` — alert-only mode for baseline visibility and rule validation)
- **Rule Management:** `ET Open` ruleset enabled and updated alongside a custom local rule (`SID 1000001`) to validate detection behavior without unnecessary internal interface load

### Verification & Proof
- **Service Health:** Suricata `WAN` (`em0`) instance shows active (`RUNNING` / green icon) under **Services > Suricata > Interfaces**
- **Rule Updates:** `Emerging Threats Open Rules` verified up to date under **Services > Suricata > Updates**
- **Detection Tests:** Confirmed alert generation under **Services > Suricata > Alerts** for both custom rule testing (`SID 1000001`: `LAB TEST ICMP on WAN`) and external reconnaissance (`SID 2009358`: `ET SCAN Nmap Scripting Engine User-Agent Detected` from `10.0.2.50` targeting `10.0.2.4:80`)
- **Screenshots:**
![Suricata WAN Interface Status](../screenshots/pfsense-suricata-interfaces.png)
![Suricata Rule Set Updates](../screenshots/pfsense-suricata-updates.png)
![Suricata Custom ICMP Rule Alerts on WAN](../screenshots/pfsense-suricata-alerts-custom.png)
![Suricata Nmap Scan and Stream Alerts on WAN](../screenshots/pfsense-suricata-alert-scan.png)   