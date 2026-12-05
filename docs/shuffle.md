## Automation (`Shuffle`)

### Role & Placement
- **Host:** `soc-docker-host` VM in the `SOC` subnet (`192.168.30.11`), running Shuffle in Docker (`shuffle-frontend`, `shuffle-backend`, `shuffle-opensearch`, and `shuffle-orborus`)
- **Purpose:** Intended to automate alert handling workflows between `Wazuh` and `TheHive`
- **RAM Discipline:** Containers use restart policy `no` and are started manually to conserve host RAM

### Configuration Summary
- **Access:** Reached from the host browser at `https://127.0.0.1:3443` via VirtualBox port forwarding
- **Database & Secrets:** Backed by OpenSearch with persistent data stored in Docker volume `soc-stack_shuffle-db-data`; the published Compose file reads `SHUFFLE_OPENSEARCH_PASSWORD` from `.env` (kept out of Git)

### Verification & Proof
- **Service & UI Health:** Confirmed Shuffle containers were running, the web UI loaded, and an admin account was created
- **Not Yet Tested:** Automated workflows, including `Wazuh → Shuffle → TheHive` alert forwarding (planned as a separate exercise or case study due to host RAM limits)
- **Screenshots:**
![Shuffle Docker Containers and Host Memory](../screenshots/shuffle-containers.png)

![Shuffle SOAR Web Interface](../screenshots/shuffle-web-login.png)
### Troubleshooting
- **Forgot admin login:** Backed up the `soc-stack_shuffle-db-data` volume, cleared it, and re-ran first-run admin setup (noting that resetting the database volume resets stored Shuffle data).