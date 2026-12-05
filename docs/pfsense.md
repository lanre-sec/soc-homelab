## Firewall & Router (`pfSense`)

### Role & Placement
- **Host:** Vagrant-managed `pfSense` CE 2.9.0 VM (`local/pfsense`) acting as the central router, firewall, local NTP server, and Suricata IDS/IPS sensor across `WAN`, `LAN`, `MNGT`, `DMZ`, and `SOC`
- **Simulated WAN & Isolation:** `em0` (`WAN`, `10.0.2.4/24`) connects to VirtualBox's shared `NatNetwork` (`10.0.2.0/24`) alongside `attacker-box`, while `em1`–`em4` attach to isolated VirtualBox internal networks (`intnet`) with no bridged adapter to the physical host network

### Configuration Summary
- **Hybrid IaC (`local/pfsense` + `Vagrantfile`):** Packaged the configured firewall into `local/pfsense` (`vagrant package --base "pfsense firewall" --output pfsense.box`) and wired multi-subnet NICs in the `Vagrantfile` with `auto_config: false` so Vagrant automates VM lifecycle without overwriting firewall interface settings
- **Interface & Gateway Mapping:** `em0` (`WAN`, `10.0.2.4/24`), `em1` (`LAN`, `192.168.50.1/24`), `em2` (`MNGT`, `192.168.10.1/24`), `em3` (`DMZ`, `192.168.20.1/24`), and `em4` (`SOC`, `192.168.30.1/24`)
- **Host WebGUI Access & Backup:** Accessible from the Windows host via `NatNetwork` port forwarding (`127.0.0.1:8443` → `10.0.2.4:8444`), with full firewall/NAT/package configurations preserved in `config.xml` (`Diagnostics > Backup & Restore`)
- **Authoritative Local NTP:** Configured `Africa/Lagos` (`WAT`, `UTC+01:00`) synced to upstream Stratum 2 peers (`2.pfsense.pool.ntp.org`) so all internal subnets share one reference clock

### Verification & Proof
- **Console & Live Kernel State:** Verified interface assignments on the console and confirmed live addressing (`ifconfig`), kernel routes (`netstat -rn -f inet`), and active packet-filter rules (`pfctl -sr`) from the shell
- **NTP & WebGUI Health:** Confirmed active Stratum 2 peer sync under `Status > NTP` and WebGUI access over `https://localhost:8443`
- **Screenshots:**
![pfSense Console Interfaces](../screenshots/pfsense-console-interfaces.png)
![pfSense Dashboard Overview](../screenshots/pfsense-dashboard-overview.png)
![pfSense Shell Ifconfig and Routes](../screenshots/pfsense-shell-ifconfig-routes.png)
![pfSense Shell pfctl Rules](../screenshots/pfsense-shell-pfctl-rules.png)
![pfSense NTP Status](../screenshots/pfsense-ntp-status.png)
![pfSense Backup and Restore](../screenshots/pfsense-backup-restore.png)
![pfSense NatNetwork Port Forwards](../screenshots/pfsense-natnetwork-forwards.png)
![pfSense Vagrant NAT Error](../screenshots/pfsense-vagrant-nat-error.png)

### Troubleshooting
- **Vagrant SSH timeout on boot:** `vagrant up pfsense` times out waiting for a guest SSH communicator because `pfSense` is a firewall appliance; confirmed successful boot directly in the VirtualBox console.
- **Duplicate VirtualBox NAT rule (`VBoxManage` `E_INVALIDARG`):** Default Vagrant `NAT` port forwarding (`2222 -> 22`) collided with an existing NAT rule (`pfsense-vagrant-nat-error.jpg`); cleared the conflicting rule and standardized `WAN` on `NatNetwork`.