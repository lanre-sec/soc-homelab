# Case Study 01: WAN-to-DMZ Web Access, Recon, and SQLi Detection

## 1. Objective & Topology
Validate outside-in HTTP reachability, network segmentation, and detection telemetry from `attacker-box` on the `WAN` side (`10.0.2.50/24`) through `pfSense` (`10.0.2.4/24`) and the `DMZ` `Nginx` + `ModSecurity` reverse proxy (`192.168.20.50`) to `OWASP Juice Shop` (`192.168.20.40`).

## 2. Observations & Evidence

### Baseline Reachability & Segmentation
- Requests from `attacker-box` through `pfSense WAN` (`http://10.0.2.4/`) and local proxy checks returned `HTTP/1.1 200 OK`, while direct access to Juice Shop (`192.168.20.40`) was restricted via `DOCKER-USER` (`juice-lock.service`).

![Attacker Full Web Path HTTP 200 via pfSense WAN](../screenshots/kali-full-web-path-200.png)

![Juice Shop DOCKER-USER Firewall Rule Blocking Direct Access](../screenshots/juice-docker-user-drop.png)

### Suricata WAN Alerts
- `Suricata` running in IDS mode (`Blocking Mode: DISABLED`) on `WAN` (`em0`) generated alerts for both custom testing (`SID 1000001`: `LAB TEST ICMP on WAN`) and external reconnaissance (`SID 2009358`: `ET SCAN Nmap Scripting Engine User-Agent Detected` from `10.0.2.50` targeting `10.0.2.4:80`).

![Suricata Custom ICMP Rule Alerts on WAN](../screenshots/pfsense-suricata-alerts-custom.png)

![Suricata Nmap Scan and Stream Alerts on WAN](../screenshots/pfsense-suricata-alert-scan.png)

### ModSecurity SQLi Detection
- Sending `id=1' OR '1'='1` from `attacker-box` to `http://10.0.2.4/` using URL encoding returned `HTTP/1.1 200` in `DetectionOnly` mode and recorded detections in `/var/log/modsec_audit.log`, including rule `942100` (*SQL Injection Attack Detected via libinjection*), rule `920350`, and rule `949110` (inbound anomaly score `8`).

![Attacker SQLi Probe Returning HTTP 200](../screenshots/kali-sqli-test.png)

![ModSecurity Audit Log Triggering Rule 942100 and Score 8](../screenshots/modsecurity-sqli-942100.png)

## 3. Key Takeaways & Next Steps
- **Detection visibility without disruption:** Alert-only monitoring on `Suricata` (`WAN`) and `DetectionOnly` mode on `ModSecurity` confirmed signature and anomaly detection while traffic flowed normally.
- **Next steps:** Forward `Nginx` and `ModSecurity` logs into `Wazuh`, test automated alert handling with `Shuffle` and `TheHive`, and decide when to enable enforcement.