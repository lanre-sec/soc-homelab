## Case Management (`TheHive`)

### Role & Placement
- **Host:** `soc-docker-host` VM in the `SOC` zone (`192.168.30.11`), running `TheHive 5.2.0-1` in Docker (`thehive`, `thehive-cassandra`, and `thehive-es`)
- **Purpose:** Tracks and manages security alerts raised by SOC tools
- **RAM Discipline:** Containers use restart policy `no` and are started manually—starting Cassandra and Elasticsearch first, then TheHive—to conserve host RAM

### Configuration Summary
- **Organisation & User:** Created the `SOC-LAB` working organisation separate from the built-in `admin` organisation, with `analyst@soc.lab` (`SOC Analyst`) assigned the `analyst` profile
- **Access:** Web interface accessed from the host browser through a VirtualBox port forward

### Verification & Proof
- **Service & Access Health:** Confirmed `thehive`, `thehive-cassandra`, and `thehive-es` were `Up`, TheHive returned HTTP `200` on the VM, and `analyst@soc.lab` signed in with analyst-level permissions (no system administration menu)
- **Case Creation:** Created manual test case `#1` (`Test case: Wazuh failed login on proxy`) as `SOC Analyst`
- **Not Yet Tested:** Automated alert forwarding from Wazuh through Shuffle into TheHive
- **Screenshots:**
 ![TheHive Organisation Setup](../screenshots/thehive-organisations.png)
![TheHive SOC-LAB Analyst User](../screenshots/thehive-users.png)
![TheHive Analyst Login View](../screenshots/thehive-analyst-login.png)
![TheHive Manual Test Case](../screenshots/thehive-test-case.png)

### Troubleshooting
- **Containers stopped after VM restart:** Restart policy is `no`; started `thehive-cassandra` and `thehive-es` first, then `thehive`.
- **Could not store cases in `admin`:** `admin` is the built-in system organisation, so created `SOC-LAB` and an `analyst` user inside it for working cases.