# Identity Services (Active Directory)

## Role & Placement
- **Host:** `AD-SERVER01`, Windows Server Core VM in the `MNGT` zone (`192.168.10.20`)
- **Purpose:** Domain controller and DNS server for the lab domain
- **Traffic Path:** Windows victim (`LAN`) -> `pfSense` -> `AD-SERVER01` (`MNGT`)

---

## Configuration Summary
- **Domain:** `ad.soc.internal` (NetBIOS `ADSOC`)
- **LAN Return Route:** `192.168.50.0/24` via `192.168.10.1`, saved on the AD server
- **Clients:** The Windows victim (`DESKTOP-LDSH8I1`) is joined to the domain
- **OUs:** `Domain Controllers`, `Workstation` (contains `analyst1` and `DESKTOP-LDSH8I1`), and `Servers` (`Users`: `analyst1` is used as the standard test account)
- **Policy:** `Workstation-Security-Policy`, the audit policy GPO, is linked to the `Workstation` OU

---

## Verification & Proof
- **Network:** Static IP `192.168.10.20` and persistent route to `192.168.50.0/24` via `192.168.10.1` confirmed in `ipconfig` and `route` output
- **Service Health:** `NTDS`, `DNS`, `KDC`, and `Netlogon` were running
- **OUs & Objects:** Verified `Domain Controllers`, `Workstation`, and `Servers` OUs exist; `analyst1` is enabled (`Domain Users` only) and both `analyst1` and `DESKTOP-LDSH8I1` sit in the `Workstation` OU
- **GPO Link:** `Workstation-Security-Policy` was enabled and linked to the `Workstation` OU
- **Domain Discovery:** The victim's SRV lookup returned `ad-server01` on port `389` (see the Windows victim section for proof)
- **Domain Logon:** The victim confirmed sign-in as `adsoc\analyst1` (see the Windows victim section for proof)

### Screenshots
![AD Domain Services](../screenshots/ad-domain-services.png)
![AD Network Config and Persistent Route](../screenshots/ad-network-config.png)
![AD GPO Status and Workstation Link](../screenshots/ad-gpo-links.png)
![AD OUs, Analyst1 User, and Workstation Computer](../screenshots/ad-users-ou.png)

---

## Troubleshooting
- **Victim could not ping AD:** The AD lab adapter had no default gateway, so there was no correct path back to the `LAN`. Added a saved route to `192.168.50.0/24` through `192.168.10.1`.