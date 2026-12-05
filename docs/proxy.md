## Reverse Proxy (`Nginx`)

### Role & Placement
- **Host:** `Nginx` reverse proxy VM in the `DMZ` (`192.168.20.50`), separated from the `OWASP Juice Shop` VM (`192.168.20.40`)
- **Traffic Path:** `attacker-box` → `pfSense WAN` (Suricata monitoring) → port forward → `Nginx` → `OWASP Juice Shop`

### Configuration Summary
- **Reverse Proxy Routing:** Forwards inbound HTTP requests on port `80` to `http://192.168.20.40`
- **Backend Access Restriction:** A persistent `DOCKER-USER` firewall rule (`juice-lock.service`) on the Juice Shop VM allows web traffic on the `DMZ` interface (`eth1`) exclusively from `192.168.20.50`

### Verification & Proof
- **Proxy Forwarding:** Requests from `attacker-box` through `pfSense WAN` (`http://10.0.2.4/`) and locally on the proxy returned `HTTP/1.1 200 OK`
- **Access Restriction:** Direct `LAN` access to `192.168.20.40` timed out once the `DOCKER-USER` rule was applied, while proxied traffic continued returning `200 OK` after reboot
- **Screenshots:**
  ![Nginx Reverse Proxy Local and DMZ HTTP 200](../screenshots/nginx-reverse-proxy-200.png)

![Juice Shop DOCKER-USER Rule Allowing Proxy 192.168.20.50](../screenshots/juice-docker-user-drop.png)

![Attacker Full Web Path HTTP 200 via pfSense WAN](../screenshots/kali-full-web-path-200.png)

### Troubleshooting
- **Connection failed:** `pfSense` `DMZ` and `MNGT` virtual networks were swapped; corrected the VirtualBox adapter assignments.
- **Wrong return path:** The proxy sent return traffic to the attacker via VirtualBox NAT; added a persistent static route through `pfSense`.