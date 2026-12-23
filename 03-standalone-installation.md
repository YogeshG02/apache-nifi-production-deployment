# 03 - Standalone Installation

## 1. Stage the archive

Place the official NiFi binary archive on the server and verify its checksum/signature against Apache's published release material.

## 2. Create service account and directories

```bash
sudo useradd --system --home-dir /opt/nifi --shell /usr/sbin/nologin nifi
sudo install -d -o nifi -g nifi /opt/nifi /var/lib/nifi
sudo install -d -o nifi -g nifi /var/log/nifi
```

## 3. Install

Use `scripts/install-nifi.sh` after reviewing it. Set `NIFI_VERSION` and `NIFI_ARCHIVE` explicitly. The script extracts the archive under `/opt/nifi` and creates a versioned directory/symlink.

## 4. Configure

- Edit `nifi.properties` for hostname, HTTPS port, repository paths and security.
- Configure a trusted certificate and private key or approved keystore.
- Configure the identity provider and authorizer.
- Set JVM heap based on capacity testing; do not allocate all system RAM to the JVM.
- Set repository directories to the planned persistent mounts.

## 5. Start and validate

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nifi
sudo systemctl status nifi
sudo journalctl -u nifi -n 100 --no-pager
```

Open the UI only over the approved HTTPS endpoint. Complete initial administrator/user authorization according to the configured authorizer.

## 6. Operational checks

Verify login, processor execution, repository persistence, restart behavior, log rotation, monitoring and backup. Do not expose the unsecured UI or sensitive bootstrap interfaces to untrusted networks.
