## Windows Endpoint (`victim` / `DESKTOP-LDSH8I1`)

### Role & Placement
- **Host:** Windows VM (`DESKTOP-LDSH8I1`) built with Vagrant and VirtualBox in the `LAN` zone (`192.168.50.30`)
- **Purpose:** Domain-joined workstation used as an internal target for attack and defense testing
- **Traffic Path:** `victim` (`LAN`) → `pfSense` (`192.168.50.1`) → other lab zones (`MNGT`, `DMZ`, `SOC`)

### Configuration Summary
- **Network & Routing:** Static IP `192.168.50.30/24` on the `LAN` internal network (`Ethernet 2`) with gateway `192.168.50.1` (persistent default route and route to `192.168.10.0/24` preferred over the Vagrant NAT interface)
- **Domain & DNS:** Pointed to Active Directory DNS (`192.168.10.20` in `MNGT`) and joined to `ad.soc.internal` (NetBIOS `ADSOC`)
- **Account & Policy:** Tested with standard non-admin domain account `ADSOC\analyst1`, with an OU and audit policy GPO configured in Active Directory

### Verification & Proof
- **Connectivity & Routes:** Confirmed gateway reachability, AD server connectivity, and persistent default/subnet routes in `route print -4` and `ipconfig /all` (including after a reboot)
- **Domain Discovery & Logon:** Verified SRV record resolution (`_ldap._tcp.dc._msdcs.ad.soc.internal` → `ad-server01.ad.soc.internal` on port `389`) and confirmed interactive sign-in as `adsoc\analyst1` on `DESKTOP-LDSH8I1`
- **Direct-Access Restriction:** Confirmed direct requests to `OWASP Juice Shop` (`192.168.20.40`) returned HTTP `200` before hardening and timed out afterward
- **Screenshots:**
![Windows Victim Network Configuration](../screenshots/victim-network-config.png)
![Windows Victim IPv4 and Persistent Routes](../screenshots/victim-routes.png)
![Windows Victim Active Directory SRV Discovery](../screenshots/victim-dc-discovery.png)
![Windows Victim Domain Logon Verification](../screenshots/victim-domain-logon.png)
### Troubleshooting
- **Gateway ping failed:** Enabled the disabled default `LAN` to `any` rule on `pfSense`.
- **AD server ping timed out:** The AD VM's lab adapter had no default gateway; added a persistent route on the AD server to `192.168.50.0/24` via `192.168.10.1`.
- **Missing `pfSense` default route on `victim`:** Added a persistent default route through `192.168.50.1` with lower metric than NAT and confirmed it persisted after reboot.