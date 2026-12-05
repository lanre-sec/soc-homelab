# SOC Home Lab

A segmented security homelab built with VirtualBox, Vagrant, and pfSense to practice network defense, intrusion detection, log monitoring, and incident case management.

> **Warning:** This lab includes a deliberately vulnerable web application (`OWASP Juice Shop`) and lab-only accounts/configurations. Keep it contained inside your isolated lab network and never expose it to a public or home network.

## Network Diagram

    [ VirtualBox NatNetwork: 10.0.2.0/24 ]
      |
      +--> Kali Attacker (10.0.2.50)
      +--> pfSense Firewall / Router (em0: 10.0.2.4 | Suricata IDS on WAN)
             |
             +--> LAN (192.168.50.0/24 | Gateway: .1)
             |      +-- Windows Victim (.30)
             |
             +--> MNGT (192.168.10.0/24 | Gateway: .1)
             |      +-- Active Directory / DNS (.20)
             |
             +--> DMZ (192.168.20.0/24 | Gateway: .1)
             |      +-- Nginx + ModSecurity WAF (.50)
             |      +-- OWASP Juice Shop (.40)
             |
             +--> SOC (192.168.30.0/24 | Gateway: .1)
                    +-- Wazuh Manager (.10)
                    +-- Docker Host (.11: TheHive, Shuffle)

Lab VMs use VirtualBox internal networks (`intnet`) and `NatNetwork` rather than bridged adapters to the physical host/home router, with shared folders, clipboard, and drag-and-drop kept disabled for containment (while keeping Vagrant/package access where configured).

## Components

| Component | Zone | IP Address | Documentation |
| :--- | :--- | :--- | :--- |
| `pfSense` (Firewall, Router, NTP) | `WAN` + Internal Zones | `10.0.2.4` (`WAN`), `.1` per internal subnet | [pfsense.md](docs/pfsense.md) |
| `Suricata` (IDS) | `pfSense` (`WAN` / `em0`) | `10.0.2.4` | [suricata.md](docs/suricata.md) |
| `attacker-box` (Kali Linux) | `WAN` (`NatNetwork`) | `10.0.2.50` | [attacker.md](docs/attacker.md) |
| `victim` (Windows Endpoint) | `LAN` | `192.168.50.30` | [windows-victim.md](docs/windows-victim.md) |
| Active Directory & DNS | `MNGT` | `192.168.10.20` | [active-directory.md](docs/active-directory.md) |
| `Nginx` (Reverse Proxy) | `DMZ` | `192.168.20.50` | [proxy.md](docs/proxy.md) |
| `ModSecurity` WAF | `DMZ` | `192.168.20.50` | [waf.md](docs/waf.md) |
| `OWASP Juice Shop` | `DMZ` | `192.168.20.40` | [juice-shop.md](docs/juice-shop.md) |
| `Wazuh` SIEM | `SOC` | `192.168.30.10` | [wazuh.md](docs/wazuh.md) |
| `TheHive` (Case Management) | `SOC` (`soc-docker-host`) | `192.168.30.11` | [thehive.md](docs/thehive.md) |
| `Shuffle` (SOAR) | `SOC` (`soc-docker-host`) | `192.168.30.11` | [shuffle.md](docs/shuffle.md) |
## Web Traffic Path

`Kali attacker (10.0.2.50)` -> `pfSense WAN (10.0.2.4, Suricata)` -> port forward -> `Nginx + ModSecurity (192.168.20.50)` -> `OWASP Juice Shop (192.168.20.40)`

## Project Status

### Built & Verified
- Segmented multi-subnet network routed through `pfSense` (`WAN`, `LAN`, `MNGT`, `DMZ`, `SOC`)
- Active Directory domain (`ad.soc.internal`) with a domain-joined Windows endpoint (`victim`) and audit policy GPO
- Reverse proxy path to `OWASP Juice Shop` with direct access from `LAN` blocked
- `Suricata` alerts triggered on `WAN` traffic
- `ModSecurity` SQL injection detection verified in `DetectionOnly` mode
- `Wazuh` agent active on `proxy` with `/var/log/auth.log` collection and authentication log testing
- `TheHive` `SOC-LAB` organisation, analyst account (`analyst@soc.lab`), and manual test case
- `Shuffle` Docker stack running, web UI reachable, and first-run admin setup completed

### Planned / Not Yet Completed
- End-to-end `Wazuh -> Shuffle -> TheHive` automated workflow (planned as a separate exercise due to host RAM constraints)
- Additional attack-and-defense scenarios and case studies
- Forwarding `Nginx` and `ModSecurity` web logs into `Wazuh`
- Switching `ModSecurity` from `DetectionOnly` to active blocking mode
- Fully automated one-command rebuild across all VMs

## Repository Files

| File / Folder | Purpose |
| :--- | :--- |
| [`Vagrantfile`](Vagrantfile) | VirtualBox VM definitions and multi-subnet network wiring |
| [`docker-compose.yml`](docker-compose.yml) | Container definitions for `TheHive` and `Shuffle` |
| [`application.conf`](application.conf) | Application configuration used with the Docker stack |
| [`.env.example`](.env.example) | Template for required environment variables (keep `.env` out of Git) |
| [`configs/`](configs/) | Sanitized `pfSense`, `Suricata`, `Nginx`, `ModSecurity`, and `Wazuh` configs |
| [`docs/`](docs/) | Component architecture notes and setup guides |
| [`case-studies/`](case-studies/) | Attack-and-defense scenarios and lab findings |

## Setup Notes
- This repository documents the homelab build and test results; it is not a single-command rebuild because custom VM boxes are not stored in Git and certain firewall/appliance steps were configured manually.
- Copy `.env.example` to `.env` alongside `docker-compose.yml` and set your own local values before starting containers.
- Virtual machines are not kept running all at once due to host hardware limits (Windows 11, AMD Ryzen 7 8-core / 16-thread CPU, 16 GB RAM / ~15.3 GB usable); start only the specific VMs needed for the active exercise or case study.