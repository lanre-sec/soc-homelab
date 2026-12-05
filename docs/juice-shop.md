## Vulnerable Web Application (`OWASP Juice Shop`)

### Role & Placement
- **Host:** Standalone `OWASP Juice Shop` VM (`192.168.20.40` inside the `DMZ` subnet)
- **Traffic Path:** Receives inbound HTTP requests exclusively through the `Nginx` + `ModSecurity` reverse proxy VM rather than allowing direct access from other internal subnets
- **Isolation & Containment:** Runs on an isolated VirtualBox internal network behind `pfSense` (no bridged adapter to the host router; shared folders, clipboard, and drag-and-drop disabled) and is halted when not actively needed to conserve host RAM

### Configuration Summary
- **Containerized Deployment:** Runs `OWASP Juice Shop` via Docker on its dedicated `DMZ` host (`192.168.20.40`)
 **Containerized Deployment:** Runs `bkimminich/juice-shop` via Docker (host port `80` → container port `3000`)
- **Direct-Access Hardening:** A `DOCKER-USER` rule on the `DMZ` adapter allows web traffic only from the Nginx proxy (`juice-lock.service` reapplies it at startup)-

## Vulnerable Web Application (`OWASP Juice Shop`)

### Verification & Proof
-![Juice Shop Container Status and Local HTTP 200](../screenshots/juice-shop-container-status.png)

![Juice Shop Direct Access Before and After](../screenshots/juice-direct-access-before-after.png)
### Troubleshooting
- **Wrong return path:** Return traffic to the LAN used VirtualBox NAT; added a saved route through `pfSense`
- **Block rule lost after restart:** Added `juice-lock.service` so the `DOCKER-USER` rule is reapplied at startup