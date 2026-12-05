## Attacker Host (`attacker-box` / Kali Linux)

### Role & Placement
- **Host:** `attacker-box` (Kali Linux)
- **Network Position:** Operates on the external/lab `WAN` (`NatNetwork`) side (`eth1` on `10.0.2.50/24`, `eth0` on `10.0.9.15/24`) outside internal lab subnets so scans and probes originate externally
- **Isolation & RAM Discipline:** Kept on VirtualBox internal/NAT lab networks (no bridged adapter to the home router; shared folders, clipboard, and drag-and-drop disabled) and halted when not actively running tests to protect the 16 GB host RAM budget

### Configuration Summary
- **Automation & Lifecycle:** Managed via Vagrant (`attacker-box`) and powered down between test runs
- **Reconnaissance & Segmentation Checks:** Used for interface/route verification (`ip -br a && ip route`), TCP SYN port scanning (`nmap -sS`), and reachability checks (`ping`)

### Verification & Proof
- **Interface & Routing State:** Confirmed active `eth0` (`10.0.9.15/24`) and `eth1` (`10.0.2.50/24`) addresses and routing entries on `attacker-box`
- **External Recon & Segmentation:** SYN scans against `10.0.2.4` on ports `22,80,443,8443` returned `filtered`, and `ping -c 3 192.168.50.1` resulted in `100% packet loss`
- **Screenshots:**
![Attacker LAN Ping Blocked](../screenshots/attacker-lan-blocked.png)
![Attacker Network Interfaces and Routes](../screenshots/attacker-network-config.png)
![Attacker Nmap Recon Scan on pfSense WAN](../screenshots/attacker-recon-scan.png)
