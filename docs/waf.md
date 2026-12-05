## Web Application Firewall (`ModSecurity`)

### Role & Placement
- **Host:** Installed on the `Nginx` reverse proxy VM (`192.168.20.50` in the `DMZ`)
- **Inspection Point:** Inspects inbound HTTP traffic passing through `Nginx` before forwarding to `OWASP Juice Shop` (`192.168.20.40`)

### Configuration Summary
- **Ruleset:** OWASP Core Rule Set (`OWASP_CRS/4.31.0-dev`)
- **Mode:** `DetectionOnly` (matches are logged for triage without blocking requests)
- **Audit Log:** `/var/log/modsec_audit.log`

### Verification & Proof
- **SQL Injection Detection:** Sending `id=1' OR '1'='1` from `attacker-box` to `http://10.0.2.4/` triggered rule `942100` (*SQL Injection Attack Detected via libinjection*) and raised rule `949110` to an inbound anomaly score of `8` (alongside rule `920350` for numeric IP `Host` header)
- **Response Behavior:** Returned HTTP `200` as expected in `DetectionOnly` mode (blocking mode not yet enabled)
- **Screenshots:**
![Attacker SQLi Probe Returning HTTP 200](../screenshots/kali-sqli-test.png)
![ModSecurity Audit Log Triggering Rule 942100 and Score 8](../screenshots/modsecurity-sqli-942100.png)

### Troubleshooting
- **No SQL injection match:** Initial test query was malformed; retested using `curl -G --data-urlencode`, which triggered rule `942100` cleanly.