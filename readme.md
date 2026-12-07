# Apache NiFi 2.13.0 – Production Deployment Guide

![Apache NiFi](https://img.shields.io/badge/Apache%20NiFi-2.13.0-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-orange)
![Java](https://img.shields.io/badge/Java-21-red)
![Deployment](https://img.shields.io/badge/Deployment-Production-success)
![Authentication](https://img.shields.io/badge/Authentication-Active%20Directory-blue)

## 1. Project Overview

This repository provides a comprehensive implementation guide for deploying **Apache NiFi 2.13.0** on **Ubuntu Server 24.04 LTS** using Java 21.

The documentation covers two production deployment models:

1. **Standalone Deployment:** A single NiFi server for independent workloads and smaller environments.
2. **Three-Node Cluster Deployment:** A distributed NiFi environment consisting of three NiFi nodes with ZooKeeper-based coordination.

It also covers enterprise authentication, authorization, network security, monitoring, vulnerability management, backup and disaster recovery.

### Key Features

- Apache NiFi 2.13.0 installation and configuration.
- Ubuntu 24.04 LTS operating system preparation.
- Java 21 runtime configuration, subject to release compatibility validation.
- Standalone and three-node cluster deployment.
- Active Directory / LDAP authentication.
- Role-based access control.
- HTTPS and TLS certificate configuration.
- ZooKeeper cluster coordination.
- Firewall and network whitelist requirements.
- Production security hardening.
- CVE and vulnerability management.
- Prometheus and Grafana monitoring.
- Backup and disaster recovery.
- Upgrade and patch management.
- Troubleshooting and operational procedures.

> **Important:** This repository is a production deployment reference. All example IP addresses, hostnames, domain names, ports, passwords, storage paths and certificates must be replaced with approved environment-specific values.

---

# 2. Technology Stack

| Component | Version / Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Apache NiFi | 2.13.0 |
| Java | OpenJDK 21, subject to release compatibility |
| Authentication | Microsoft Active Directory / LDAP |
| Secure LDAP | LDAPS |
| Web Access | HTTPS |
| Deployment Models | Standalone / Three-Node Cluster |
| Cluster Coordination | Apache ZooKeeper |
| Load Balancer | HAProxy / Nginx |
| Monitoring | Prometheus / Grafana |
| OS Monitoring | Node Exporter |
| Service Management | systemd |
| Security | TLS, RBAC, LDAP, Firewall |

**Release validation:** Before installation, confirm the Java runtime requirements, operating system compatibility, configuration syntax and supported features against the official documentation for the exact NiFi 2.13.0 release.

---

# 3. Repository Structure

Recommended GitHub repository name:

`apache-nifi-production-deployment`

```text
apache-nifi-production-deployment/
│
├── README.md
│
├── docs/
│   ├── 01-architecture.md
│   ├── 02-prerequisites.md
│   ├── 03-standalone-installation.md
│   ├── 04-cluster-installation.md
│   ├── 05-zookeeper-configuration.md
│   ├── 06-ad-ldap-authentication.md
│   ├── 07-tls-certificates.md
│   ├── 08-authorization-rbac.md
│   ├── 09-firewall-whitelist.md
│   ├── 10-security-hardening.md
│   ├── 11-cve-vulnerability-management.md
│   ├── 12-monitoring-grafana.md
│   ├── 13-backup-disaster-recovery.md
│   ├── 14-upgrade-patching.md
│   ├── 15-troubleshooting.md
│   └── 16-production-checklist.md
│
├── diagrams/
│   ├── standalone-architecture.mmd
│   ├── cluster-architecture.mmd
│   ├── security-architecture.mmd
│   └── dataflow-architecture.mmd
│
├── configurations/
│   ├── standalone/
│   ├── cluster/
│   ├── zookeeper/
│   ├── ldap/
│   ├── systemd/
│   └── monitoring/
│
├── scripts/
│   ├── os-prerequisites.sh
│   ├── install-nifi.sh
│   └── validate-nifi.sh
│
└── security/
    ├── CVE-REGISTER.md
    ├── SECURITY-CHECKLIST.md
    └── PATCH-MANAGEMENT.md
```

Keep passwords, private keys, keystore passwords, truststore passwords, sensitive properties keys and production secrets out of Git.

---

# 4. Architecture Overview

## 4.1 Standalone Deployment Architecture

A standalone deployment consists of one NiFi application server. Users access the NiFi UI through HTTPS, while NiFi communicates with enterprise systems such as databases, APIs, file servers and Active Directory.

```mermaid
flowchart TB
    subgraph CLIENT["USER / ACCESS LAYER"]
        U["Administrators and Application Users"]
    end

    subgraph ACCESS["NETWORK / SECURITY LAYER"]
        FW["Enterprise Firewall"]
        LB["HAProxy / Nginx<br/>HTTPS :443"]
    end

    subgraph SERVER["UBUNTU 24.04 - APPLICATION SERVER"]
        subgraph NIFI["APACHE NIFI 2.13.0"]
            WEB["NiFi Web UI / REST API<br/>HTTPS :8443"]
            AUTH["Authentication and Authorization"]
            ENGINE["Flow Engine<br/>Processors / Connections"]

            WEB --> ENGINE
            AUTH --> WEB
        end

        subgraph STORAGE["LOCAL PERSISTENT STORAGE"]
            FR["FlowFile Repository"]
            CR["Content Repository"]
            PR["Provenance Repository"]
            DR["Database Repository"]
        end

        ENGINE <--> FR
        ENGINE <--> CR
        ENGINE <--> PR
        ENGINE <--> DR
    end

    subgraph ENTERPRISE["ENTERPRISE SERVICES"]
        AD["Active Directory<br/>LDAPS :636"]
        DB[("Database Servers")]
        API["External APIs"]
        FILE["File / SFTP Servers"]
    end

    subgraph MONITOR["MONITORING"]
        NODE["Node Exporter"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        NODE --> PROM --> GRAF
    end

    U --> FW --> LB --> WEB
    AUTH <-->|LDAPS| AD
    ENGINE <-->|Database Protocols| DB
    ENGINE <-->|HTTPS| API
    ENGINE <-->|Approved File Transfer| FILE
    PROM -.->|NiFi Metrics| ENGINE
```

### Standalone Components

| Component | Responsibility |
|---|---|
| Firewall | Network access control |
| Load Balancer | Optional HTTPS reverse proxy |
| NiFi Web UI | User interface and REST API |
| NiFi Flow Engine | Executes dataflows |
| Active Directory | User authentication and group identity |
| FlowFile Repository | Stores FlowFile metadata |
| Content Repository | Stores FlowFile content |
| Provenance Repository | Stores data lineage and history |
| Database Repository | Stores internal metadata |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

**Availability consideration:** A standalone deployment has one NiFi application-server failure domain. A load balancer in front of a single server does not provide application high availability.

## 4.2 Three-Node Cluster Architecture

A production cluster contains three NiFi nodes. ZooKeeper provides cluster coordination, and each NiFi node maintains its own local repositories.

```mermaid
flowchart TB
    USERS["Administrators / Application Users"]

    subgraph ACCESS["ACCESS AND SECURITY LAYER"]
        FW["Enterprise Firewall"]
        LB["HAProxy / Nginx<br/>HTTPS :443"]
    end

    subgraph CLUSTER["UBUNTU 24.04 - APACHE NIFI 2.13.0 CLUSTER"]
        direction LR

        subgraph N1["NIFI NODE 01"]
            A1["NiFi Application"]
            A1R["Local Repositories<br/>FlowFile / Content / Provenance"]
            A1 --> A1R
        end

        subgraph N2["NIFI NODE 02"]
            A2["NiFi Application"]
            A2R["Local Repositories<br/>FlowFile / Content / Provenance"]
            A2 --> A2R
        end

        subgraph N3["NIFI NODE 03"]
            A3["NiFi Application"]
            A3R["Local Repositories<br/>FlowFile / Content / Provenance"]
            A3 --> A3R
        end
    end

    subgraph COORD["ZOOKEEPER COORDINATION LAYER"]
        Z1["ZooKeeper 01"]
        Z2["ZooKeeper 02"]
        Z3["ZooKeeper 03"]
    end

    subgraph IDENTITY["IDENTITY MANAGEMENT"]
        AD["Active Directory<br/>LDAPS :636"]
    end

    subgraph DATA["EXTERNAL DATA SOURCES"]
        DB[("Database Servers")]
        API["External APIs"]
        SFTP["File / SFTP Servers"]
        MQ["Message Brokers"]
    end

    subgraph MONITOR["MONITORING LAYER"]
        NE["Node Exporter"]
        PROM["Prometheus"]
        GRAF["Grafana"]
        NE --> PROM --> GRAF
    end

    USERS --> FW --> LB
    LB --> A1
    LB --> A2
    LB --> A3

    A1 <-->|Cluster Protocol TLS| A2
    A2 <-->|Cluster Protocol TLS| A3
    A1 <-->|Cluster Protocol TLS| A3

    A1 <-->|ZooKeeper Client| Z1
    A1 <-->|ZooKeeper Client| Z2
    A1 <-->|ZooKeeper Client| Z3

    A2 <-->|ZooKeeper Client| Z1
    A2 <-->|ZooKeeper Client| Z2
    A2 <-->|ZooKeeper Client| Z3

    A3 <-->|ZooKeeper Client| Z1
    A3 <-->|ZooKeeper Client| Z2
    A3 <-->|ZooKeeper Client| Z3

    Z1 <-->|Quorum| Z2
    Z2 <-->|Quorum| Z3
    Z1 <-->|Quorum| Z3

    A1 <-->|LDAPS| AD
    A2 <-->|LDAPS| AD
    A3 <-->|LDAPS| AD

    A1 --> DB
    A2 --> API
    A3 --> SFTP
    A1 --> MQ

    PROM -.-> A1
    PROM -.-> A2
    PROM -.-> A3
```

### Cluster Component Responsibilities

| Component | Responsibility |
|---|---|
| Load Balancer | Distributes user access across NiFi nodes |
| NiFi Node 01 | Executes dataflows |
| NiFi Node 02 | Executes dataflows |
| NiFi Node 03 | Executes dataflows |
| ZooKeeper | Cluster coordination and state management |
| Active Directory | Authentication and group identity |
| Local Repositories | Node-specific flow and content storage |
| Prometheus | Monitoring data collection |
| Grafana | Dashboard and alert visualization |

### Cluster Design Principles

- Use the same NiFi version on every cluster node.
- Use a compatible Java runtime on all nodes.
- Configure unique hostnames and certificates.
- Configure mutually authenticated TLS for cluster communication.
- Keep the sensitive properties key consistent across nodes.
- Configure ZooKeeper as a secured ensemble.
- Use local repository storage for each node.
- Synchronize system time.
- Restrict cluster ports to approved node addresses.
- Test node failure and recovery.
- Use appropriate load-balancer health checks.

A cluster does not automatically make every dataflow or external integration fault tolerant. Design processors, source systems, destination systems and failure handling accordingly.

## 4.3 Example Infrastructure IP Plan

All values below are placeholders.

| Component | Hostname | Example IP |
|---|---|---|
| Standalone NiFi | nifi-standalone | 10.1.5.11 |
| Cluster Node 1 | nifi-node01 | 10.1.5.21 |
| Cluster Node 2 | nifi-node02 | 10.1.5.22 |
| Cluster Node 3 | nifi-node03 | 10.1.5.23 |
| Load Balancer | nifi-lb | 10.1.5.20 |
| ZooKeeper 1 | zk01 | 10.1.5.31 |
| ZooKeeper 2 | zk02 | 10.1.5.32 |
| ZooKeeper 3 | zk03 | 10.1.5.33 |

Example application URL:

`https://nifi.example.local/nifi`

Use approved DNS records and certificates with the correct Subject Alternative Names.

---

# 5. Hardware and Software Prerequisites

## 5.1 Suggested Server Sizing

These are initial planning estimates, not official Apache minimum requirements.

| Resource | Standalone | Each Cluster Node |
|---|---:|---:|
| CPU | 8 vCPU | 8–16 vCPU |
| RAM | 16 GB | 32 GB |
| JVM Heap | 6–8 GB | 12–16 GB |
| OS Disk | 50 GB | 50 GB |
| Content Repository | 200 GB | 200 GB |
| FlowFile Repository | 50 GB | 50 GB |
| Provenance Repository | 100 GB | 100 GB |

Final sizing depends on:

- Data ingestion rate.
- Average FlowFile size.
- Number of processors.
- Number of concurrent tasks.
- Queue sizes.
- Provenance retention.
- Content retention.
- Back-pressure configuration.
- External service response time.

### Storage Recommendations

NiFi maintains multiple repositories.

| Repository | Purpose |
|---|---|
| FlowFile Repository | FlowFile metadata and queue state |
| Content Repository | Actual FlowFile content |
| Provenance Repository | Data lineage and event history |
| Database Repository | Internal metadata |

Recommended practices:

- Use reliable, low-latency storage.
- Separate repositories onto appropriate filesystems where possible.
- Monitor disk capacity and inode usage.
- Configure repository retention.
- Avoid 100% disk utilization.
- Do not share active repository directories between cluster nodes.

## 5.2 Operating System Preparation

Run on every NiFi server:

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
  curl \
  wget \
  unzip \
  tar \
  vim \
  net-tools \
  chrony \
  ca-certificates \
  openssl \
  ldap-utils
```

Verify operating system:

```bash
cat /etc/os-release
uname -a
```

Verify hostname:

```bash
hostnamectl
```

## 5.3 Time Synchronization

Time synchronization is important for TLS certificates, authentication, logs and cluster operations.

```bash
sudo systemctl enable --now chrony

chronyc tracking
chronyc sources -v
timedatectl
```

Use approved enterprise NTP servers.

## 5.4 Java Installation

Install the Java version supported by the exact NiFi release.

Example where OpenJDK 21 is confirmed compatible:

```bash
sudo apt install -y openjdk-21-jdk
```

Validate:

```bash
java -version
javac -version
readlink -f "$(which java)"
```

Confirm the installed Java path:

```bash
readlink -f /usr/bin/java
```

Do not proceed until the runtime compatibility has been verified against the official release requirements.

---

# 6. Standalone NiFi Installation

## 6.1 Create a Dedicated Service Account

```bash
sudo groupadd --system nifi

sudo useradd \
  --system \
  --gid nifi \
  --home-dir /opt/nifi \
  --shell /usr/sbin/nologin \
  nifi
```

Create required directories:

```bash
sudo mkdir -p /opt/nifi
sudo mkdir -p /etc/nifi
sudo mkdir -p /data/nifi/content_repository
sudo mkdir -p /data/nifi/flowfile_repository
sudo mkdir -p /data/nifi/provenance_repository
sudo mkdir -p /data/nifi/database_repository
sudo mkdir -p /var/log/nifi
```

Set ownership:

```bash
sudo chown -R nifi:nifi /opt/nifi
sudo chown -R nifi:nifi /data/nifi
sudo chown -R nifi:nifi /var/log/nifi
```

## 6.2 Download Apache NiFi

Download NiFi 2.13.0 Standard binary distribution from:

https://nifi.apache.org/download/

Example:

```bash
cd /opt

sudo wget https://downloads.apache.org/nifi/2.13.0/nifi-2.13.0-bin.zip
```

Use the current official mirror URL if the example URL changes.

### Verify Download

Check SHA-512:

```bash
sha512sum nifi-2.13.0-bin.zip
```

Compare it with the checksum published by Apache.

Also verify the OpenPGP signature using the official Apache release signing key.

Do not install an archive that fails integrity or signature verification.

## 6.3 Extract NiFi

```bash
sudo unzip nifi-2.13.0-bin.zip -d /opt/

sudo chown -R nifi:nifi /opt/nifi-2.13.0

sudo ln -s /opt/nifi-2.13.0 /opt/nifi/current
```

## 6.4 Configure Java

Edit:

```bash
sudo vi /opt/nifi/current/conf/bootstrap.conf
```

Set the actual Java executable path:

```properties
java=/usr/lib/jvm/java-21-openjdk-amd64/bin/java
```

Validate that the executable exists before restarting NiFi.

## 6.5 Configure NiFi Properties

Edit:

```bash
sudo vi /opt/nifi/current/conf/nifi.properties
```

Review the HTTPS configuration:

```properties
nifi.web.https.host=nifi.example.local
nifi.web.https.port=8443

nifi.security.keystore=/etc/nifi/keystore.p12
nifi.security.keystoreType=PKCS12

nifi.security.truststore=/etc/nifi/truststore.p12
nifi.security.truststoreType=PKCS12
```

Review the repository paths:

```properties
nifi.content.repository.directory.default=/data/nifi/content_repository

nifi.flowfile.repository.directory=/data/nifi/flowfile_repository

nifi.provenance.repository.directory.default=/data/nifi/provenance_repository

nifi.database.directory=/data/nifi/database_repository
```

These are configuration examples, not a complete replacement for the release-provided `nifi.properties`.

Preserve the other release defaults and review all security and storage settings before deployment.

## 6.6 Sensitive Properties

NiFi uses a sensitive properties key to protect sensitive configuration values.

Requirements:

- Generate a strong key using the documented NiFi procedure.
- Protect the key with restrictive file permissions.
- Store it in an approved secret-management system.
- Back it up securely.
- Do not commit it to Git.
- Preserve it during migration and recovery.

For a cluster, configure the same required sensitive properties key on all nodes.

## 6.7 Start and Stop NiFi

Use the release-provided service management procedure. Confirm that the service starts and shuts down cleanly.

Example CLI commands:

```bash
sudo -u nifi /opt/nifi/current/bin/nifi.sh start

sudo -u nifi /opt/nifi/current/bin/nifi.sh status

sudo -u nifi /opt/nifi/current/bin/nifi.sh stop
```

If using systemd, install and validate the service using the supported NiFi service installation mechanism.

Check:

```bash
systemctl status nifi
journalctl -u nifi -f
```

Do not assume that an arbitrary custom systemd unit has the correct process type or shutdown behavior. Test the exact service lifecycle before production use.

## 6.8 Verify Standalone Installation

Check status:

```bash
sudo -u nifi /opt/nifi/current/bin/nifi.sh status
```

Check logs:

```bash
tail -f /opt/nifi/current/logs/nifi-app.log
```

Test HTTPS:

```bash
curl -v https://nifi.example.local:8443/nifi/
```

Use certificate validation in production. Do not permanently disable TLS verification.

Expected URL:

`https://nifi.example.local:8443/nifi`

---

# 7. Three-Node Cluster Installation

## 7.1 Cluster Prerequisites

Before building the cluster, confirm:

- All nodes use the same NiFi version.
- All nodes use a compatible Java runtime.
- DNS resolution works between nodes.
- System time is synchronized.
- TLS certificates are valid.
- Cluster protocol ports are reachable.
- ZooKeeper is available and secured.
- Authorization configuration is consistent.
- Sensitive properties keys are consistent.
- Repository directories are local to each node.

Example:

| Node | Hostname | HTTPS Port |
|---|---|---:|
| Node 1 | nifi-node01.example.local | 8443 |
| Node 2 | nifi-node02.example.local | 8443 |
| Node 3 | nifi-node03.example.local | 8443 |

## 7.2 Cluster Configuration

Edit `nifi.properties` on each node.

Example common settings:

```properties
nifi.cluster.is.node=true

nifi.cluster.node.protocol.port=11443

nifi.zookeeper.connect.string=zk01.example.local:2181,zk02.example.local:2181,zk03.example.local:2181

nifi.zookeeper.root.node=/nifi

nifi.state.management.provider.cluster=zk-provider
```

The `zk-provider` identifier must match the cluster state provider configured in `state-management.xml`.

Node-specific host configuration:

**Node 1**

```properties
nifi.cluster.node.address=nifi-node01.example.local
```

**Node 2**

```properties
nifi.cluster.node.address=nifi-node02.example.local
```

**Node 3**

```properties
nifi.cluster.node.address=nifi-node03.example.local
```

These are illustrative settings. Configure all additional cluster, TLS, load-balancing and state-management properties using the NiFi 2.13.0 documentation.

## 7.3 Cluster Security

- Configure mutual TLS for node communication.
- Use a unique private key and certificate for each node.
- Restrict cluster protocol ports to the cluster nodes.
- Use a trusted CA dedicated or appropriately scoped for cluster identities.
- Keep authorization settings consistent.
- Restrict access to ZooKeeper.
- Protect node configuration and sensitive properties.
- Avoid exposing cluster endpoints to public networks.

## 7.4 Cluster Validation

Check NiFi status on each node:

```bash
sudo -u nifi /opt/nifi/current/bin/nifi.sh status
```

Check logs:

```bash
tail -f /opt/nifi/current/logs/nifi-app.log
```

Validate using the NiFi UI:

1. Log in using an authorized account.
2. Open cluster management.
3. Confirm all three nodes are connected.
4. Check for disconnected or connecting nodes.
5. Verify flow consistency.
6. Test controlled node shutdown and recovery.
7. Verify dataflow behavior during a node outage.

---

# 8. ZooKeeper Deployment

ZooKeeper provides cluster coordination.

A three-member ensemble is a common production starting point.

| Member | Hostname |
|---|---|
| ZooKeeper 1 | zk01.example.local |
| ZooKeeper 2 | zk02.example.local |
| ZooKeeper 3 | zk03.example.local |

Example ZooKeeper configuration:

```properties
tickTime=2000
initLimit=10
syncLimit=5

dataDir=/data/zookeeper

clientPort=2181

server.1=zk01.example.local:2888:3888
server.2=zk02.example.local:2888:3888
server.3=zk03.example.local:2888:3888
```

Configure the appropriate `myid` file on each server:

| Server | myid |
|---|---:|
| zk01 | 1 |
| zk02 | 2 |
| zk03 | 3 |

Example on ZooKeeper 1:

```bash
echo 1 | sudo tee /data/zookeeper/myid
```

Use `2` and `3` on the other members.

### ZooKeeper Security

- Restrict client port access to approved NiFi nodes.
- Restrict quorum and leader-election ports to ZooKeeper members.
- Enable authentication and ACLs.
- Configure TLS where supported by the deployed version.
- Protect data and transaction logs.
- Monitor ensemble quorum.
- Back up using supported procedures.
- Never expose ZooKeeper to public or user networks.

The sample configuration is not a complete hardened ZooKeeper configuration. Follow the official documentation for the deployed version.

---

# 9. Active Directory / LDAP Authentication

## 9.1 Authentication Architecture

```mermaid
sequenceDiagram
    participant User
    participant NiFi
    participant AD as Active Directory

    User->>NiFi: Open HTTPS login page
    NiFi->>AD: LDAP authentication over TLS
    AD-->>NiFi: Authentication result
    NiFi->>NiFi: Evaluate authorization policies
    NiFi-->>User: Allow or deny access
```

Authentication verifies the user's identity. Authorization determines which NiFi resources the user can access.

## 9.2 Example Active Directory Configuration

Replace all example values with actual organizational values.

| Parameter | Example |
|---|---|
| AD Domain | example.local |
| Domain Controller | dc01.example.local |
| LDAP URL | ldaps://dc01.example.local:636 |
| Base DN | DC=example,DC=local |
| Bind Account | svc_nifi |
| User Search Base | OU=Users,DC=example,DC=local |
| Group Search Base | OU=Groups,DC=example,DC=local |

## 9.3 Suggested AD Groups

| AD Group | Purpose |
|---|---|
| GG_NIFI_ADMIN | Platform administrators |
| GG_NIFI_DEVELOPER | Flow developers |
| GG_NIFI_OPERATOR | Operations team |
| GG_NIFI_VIEWER | Read-only users |

These are example group names, not actual directory objects.

## 9.4 Test LDAPS Connectivity

```bash
nc -zv dc01.example.local 636
```

Check certificate:

```bash
openssl s_client \
  -connect dc01.example.local:636 \
  -servername dc01.example.local
```

Test LDAP search:

```bash
ldapsearch -H ldaps://dc01.example.local:636 \
  -D "CN=svc_nifi,OU=Service Accounts,DC=example,DC=local" \
  -W \
  -b "DC=example,DC=local" \
  "(sAMAccountName=testuser)"
```

Use the actual approved bind account DN and directory search base.

## 9.5 Configure LDAP Login Identity Provider

Edit:

```bash
sudo vi /opt/nifi/current/conf/login-identity-providers.xml
```

Configure an LDAP provider using the structure and property names from the exact NiFi 2.13.0 release.

Important settings include:

- LDAP URL.
- Bind DN.
- Bind password.
- User search base.
- User search filter.
- Identity strategy.
- Authentication expiration.
- TLS trust configuration.

Illustrative values:

```text
LDAP URL:
ldaps://dc01.example.local:636

User Search Base:
OU=Users,DC=example,DC=local

User Search Filter:
(sAMAccountName={0})

Identity Strategy:
USE_USERNAME
```

Configure the login provider identifier in `nifi.properties`:

```properties
nifi.security.user.login.identity.provider=ldap-provider
```

The identifier must match the provider identifier in the XML file.

**Important:** Preserve the full release-provided XML structure. Do not replace it with an incomplete example. Store the LDAP bind password securely and restrict configuration access.

## 9.6 Configure LDAP User and Group Provider

Configure the user and group provider in `authorizers.xml` where AD user and group synchronization is required.

Review:

- LDAP URL and TLS trust.
- Bind identity.
- User search base and filter.
- User identity attribute.
- Group search base and filter.
- Group membership attribute.
- Synchronization interval.
- Referral handling.
- Paging and timeout values.

For Active Directory, group membership commonly uses the `member` attribute containing member distinguished names. Validate the actual directory structure and search filters.

Authentication and group synchronization are separate functions. Both must be configured and tested.

---

# 10. NiFi Authorization and RBAC

Configure NiFi authorization separately from login authentication.

Typical role mapping:

| Role | Access |
|---|---|
| Administrator | Platform administration |
| Developer | Create and modify approved flows |
| Operator | Operate approved flows |
| Viewer | Read-only access |

### Security Best Practices

- Apply least privilege.
- Avoid granting administrator rights to all users.
- Restrict process group write permissions.
- Restrict access to sensitive parameter contexts.
- Review controller service access.
- Audit authorization changes.
- Remove obsolete user access.
- Test permissions using representative accounts.

**Important:** Write access to a process group is highly privileged. Users who can modify a flow may be able to configure processors or extensions that execute code with the NiFi service account's operating system privileges. Grant write access only to trusted users.

Follow the current NiFi security documentation for component restrictions and authorization behavior.

---

# 11. TLS and Certificate Management

## 11.1 Certificate Requirements

Use certificates issued by the organization's approved Certificate Authority.

Certificates should include:

- Correct Subject Alternative Names.
- Correct DNS hostnames.
- Valid validity dates.
- Appropriate key usage.
- Appropriate extended key usage.
- Approved key sizes and algorithms.
- Complete trusted certificate chain.

For a cluster:

- Each node must have its own private key and certificate.
- Nodes must trust the certificates required for cluster communication.
- Use mutual TLS for cluster communication.
- Restrict trusted CAs to approved cluster identities where practical.
- Protect private keys with restrictive permissions.

## 11.2 Certificate Validation

```bash
openssl x509 -in nifi-node01.crt \
  -noout -subject -issuer -dates -ext subjectAltName
```

Validate HTTPS:

```bash
openssl s_client \
  -connect nifi-node01.example.local:8443 \
  -servername nifi-node01.example.local
```

## 11.3 Certificate Renewal

Document the following:

1. Certificate expiry monitoring.
2. Renewal request and approval.
3. Certificate deployment.
4. Truststore update.
5. Planned restart or reload.
6. UI and cluster connectivity validation.
7. Rollback procedure.

Never distribute private keys through email or a public GitHub repository.

---

# 12. Firewall and Network Whitelist

The following is an initial planning matrix. Final rules must be confirmed against the actual NiFi configuration and approved by the network/security teams.

| Source | Destination | Port | Protocol | Purpose |
|---|---|---:|---|---|
| Admin Network | Load Balancer | 443 | TCP | HTTPS user access |
| Load Balancer | NiFi Nodes | 8443 | TCP | HTTPS backend |
| NiFi Node 1 | NiFi Node 2/3 | 11443 | TCP | Cluster protocol example |
| NiFi Node 2 | NiFi Node 1/3 | 11443 | TCP | Cluster protocol example |
| NiFi Node 3 | NiFi Node 1/2 | 11443 | TCP | Cluster protocol example |
| NiFi Nodes | ZooKeeper | 2181 | TCP | ZooKeeper client example |
| ZooKeeper Members | ZooKeeper Members | 2888 | TCP | Quorum communication |
| ZooKeeper Members | ZooKeeper Members | 3888 | TCP | Leader election |
| NiFi Nodes | AD Domain Controllers | 636 | TCP | LDAPS |
| NiFi Nodes | DNS Servers | 53 | TCP/UDP | DNS |
| NiFi Nodes | NTP Servers | 123 | UDP | Time synchronization |
| Monitoring Server | NiFi Nodes | As configured | TCP | Metrics |
| Admin Jump Host | NiFi Nodes | 22 | TCP | SSH administration |

### Additional Firewall Considerations

- Confirm the actual cluster protocol port.
- Confirm the connection load-balancing port if enabled.
- Configure Site-to-Site ports only when Site-to-Site is enabled.
- Document ports used by listening processors.
- Document database, API, message broker and file-transfer destinations.
- Restrict SSH to approved jump hosts.
- Do not expose ZooKeeper to user networks.
- Restrict access to the NiFi REST API.
- Review ingress and egress rules separately.

The Site-to-Site RAW port and cluster load-balancing port must be checked in the deployed NiFi properties. Do not assume that an example port is enabled.

---

# 13. Production Security Hardening

## 13.1 Operating System Hardening

- Apply approved OS security updates.
- Use a dedicated non-root NiFi account.
- Disable unnecessary services.
- Restrict SSH access.
- Configure host firewall rules.
- Enable audit logging.
- Configure approved endpoint protection.
- Synchronize system time.
- Monitor disk and filesystem health.

## 13.2 NiFi Hardening

- Enforce HTTPS.
- Use LDAPS for AD authentication.
- Configure a strong sensitive properties key.
- Enable secure cluster communication.
- Restrict process group write access.
- Restrict script and command-execution processors.
- Review third-party NARs before deployment.
- Protect parameter contexts.
- Restrict REST API access.
- Review proxy host and forwarded-header configuration.
- Keep NiFi and bundled dependencies patched.

## 13.3 Secrets Management

Never commit these to Git:

- LDAP bind passwords.
- Database passwords.
- API tokens.
- Private keys.
- Keystore passwords.
- Truststore passwords.
- NiFi sensitive properties key.
- Production parameter values.

Use an approved enterprise vault or secret-management solution.

## 13.4 Reverse Proxy Security

When using HAProxy or Nginx:

- Enforce HTTPS for user access.
- Prefer HTTPS between proxy and backend NiFi nodes.
- Configure approved proxy hostnames.
- Configure the correct context path.
- Configure forwarded headers appropriately.
- Restrict direct access to backend nodes where practical.
- Validate redirects and absolute URLs.
- Test UI, authentication and API access through the proxy.

---

# 14. CVE and Vulnerability Management

NiFi 2.13.0 was released on 26 November 2026. Apache's security advisories published on 1 December 2026 include vulnerabilities fixed in this release.

The following table summarizes the published advisories relevant to NiFi 2.13.0.

| CVE | Severity | Affected Versions | Fixed Version |
|---|---|---|---|
| CVE-2026-116636 | Medium | 1.14.0–2.12.0 | 2.13.0 |
| CVE-2026-116607 | Medium | 1.0.0–2.12.0 | 2.13.0 |
| CVE-2026-111725 | Medium | 1.10.0–2.12.0 | 2.13.0 |
| CVE-2026-107165 | Medium | 1.18.0–2.12.0 | 2.13.0 |
| CVE-2026-107164 | Low | 1.18.0–2.12.0 | 2.13.0 |
| CVE-2026-107163 | High | 2.0.0–2.12.0 | 2.13.0 |
| CVE-2026-97734 | Low | 1.10.0–2.12.0 | 2.13.0 |
| CVE-2026-97733 | Medium | 1.0.0–2.12.0 | 2.13.0 |

### Important CVE Applicability Notes

- CVE-2026-116636 concerns X.509 client certificate authentication. Apache states that other interactive authentication strategies are not affected by this specific issue.
- CVE-2026-116607 concerns Jolt Transform preview functionality and has applicability conditions relating to the relevant NAR.
- CVE-2026-107165 is described as affecting standalone deployments, not clustered deployments.
- CVE-2026-107163 concerns cluster request identity handling in earlier NiFi 2.x versions.
- Actual applicability depends on enabled features, extensions and configuration.

**Important:** NiFi 2.13.0 does not automatically mean the entire operating system and application stack are vulnerability-free. Java, Ubuntu packages, third-party NARs, libraries and external services must be assessed separately.

## CVE Management Process

1. Review Apache NiFi security advisories.
2. Review the National Vulnerability Database.
3. Identify affected versions and components.
4. Check deployed features and extensions.
5. Assess severity and business exposure.
6. Identify a supported upgrade or mitigation.
7. Obtain change approval.
8. Test in a non-production environment.
9. Apply the patch.
10. Validate application and cluster health.
11. Update the vulnerability register.

Official reference:

https://nifi.apache.org/documentation/security/

---

# 15. Monitoring with Prometheus and Grafana

Monitoring must cover the operating system, JVM, NiFi application and cluster.

## 15.1 Operating System Monitoring

Use Node Exporter or an approved monitoring agent.

Monitor:

- CPU utilization.
- Memory utilization.
- Swap usage.
- Disk capacity.
- Disk I/O.
- Inode usage.
- Network traffic.
- Process availability.

## 15.2 NiFi Application Monitoring

Use a supported NiFi reporting task, exporter or secured API integration.

Monitor:

- NiFi availability.
- JVM heap usage.
- Garbage collection.
- Processor status.
- Queue FlowFile count.
- Queue content size.
- Back pressure.
- Content repository usage.
- FlowFile repository usage.
- Provenance repository usage.
- Cluster membership.
- Dataflow errors.
- Authentication failures.
- Certificate expiry.

Do not assume that a default NiFi installation automatically provides every metric in Prometheus format. Configure and validate the selected metrics integration.

## 15.3 Suggested Alerts

| Alert | Condition |
|---|---|
| NiFi Down | Health check fails |
| Node Disconnected | Cluster node disconnected |
| High CPU | Sustained CPU above approved threshold |
| High Memory | JVM heap above approved threshold |
| Disk Critical | Repository filesystem reaches critical threshold |
| Queue Buildup | Queue exceeds approved count or size |
| Processor Failure | Repeated processor failures |
| Certificate Expiry | Certificate approaching expiry |
| ZooKeeper Quorum | Required quorum unavailable |
| LDAP Failure | Repeated authentication or directory connectivity failure |

Tune alert thresholds according to the actual workload and operational baseline.

---

# 16. Backup and Disaster Recovery

## 16.1 Backup Scope

Back up the following according to the approved schedule:

- NiFi configuration files.
- Flow definitions.
- Authorizer configuration and policy data.
- Login identity provider configuration.
- Sensitive properties key.
- TLS certificates and private keys.
- Keystores and truststores.
- Custom NARs.
- Scripts and custom assets.
- Parameter contexts and protected values.
- ZooKeeper state using supported procedures.
- Service configuration and deployment scripts.

Encrypt backups and restrict access.

## 16.2 Repository Backup

NiFi repositories are active operational data stores.

Do not assume that copying repository directories while NiFi is running produces a consistent backup.

Use supported backup and recovery procedures. Define whether the recovery objective requires restoring repository state or restoring flow configuration and replaying or re-ingesting data.

Do not blindly restore standalone repository directories into a cluster or copy one node's active repositories to another node.

## 16.3 Disaster Recovery Plan

Document:

- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Backup frequency.
- Backup retention.
- Off-site backup location.
- Encryption and key recovery.
- Certificate recovery.
- ZooKeeper recovery.
- Flow recovery.
- External system recovery.
- DR failover.
- DR failback.
- Recovery validation.

Perform periodic DR tests and document the results.

---

# 17. Upgrade and Patch Management

Follow a controlled upgrade process:

1. Review the official NiFi release notes.
2. Review migration guidance.
3. Review security advisories.
4. Confirm Java compatibility.
5. Back up configuration and required state.
6. Test in a non-production environment.
7. Validate custom NAR compatibility.
8. Plan cluster upgrade sequencing according to official documentation.
9. Obtain change approval.
10. Perform the upgrade.
11. Validate login, dataflows and integrations.
12. Confirm cluster membership.
13. Update documentation and change records.

Do not replace a production NiFi installation without preserving the required configuration, sensitive properties key, certificates, extensions and state.

Official download page:

https://nifi.apache.org/download/

---

# 18. Troubleshooting

## 18.1 Check NiFi Status

```bash
sudo -u nifi /opt/nifi/current/bin/nifi.sh status
```

## 18.2 Application Logs

```bash
tail -f /opt/nifi/current/logs/nifi-app.log
```

## 18.3 Bootstrap Logs

```bash
tail -f /opt/nifi/current/logs/nifi-bootstrap.log
```

## 18.4 Listening Ports

```bash
sudo ss -lntp
```

## 18.5 Disk Space

```bash
df -h
df -i
```

## 18.6 Memory

```bash
free -h
```

## 18.7 Java

```bash
java -version
ps -ef | grep -i nifi
```

## 18.8 LDAPS Connectivity

```bash
nc -zv dc01.example.local 636
```

```bash
openssl s_client \
  -connect dc01.example.local:636 \
  -servername dc01.example.local
```

## 18.9 ZooKeeper Connectivity

```bash
nc -zv zk01.example.local 2181
nc -zv zk02.example.local 2181
nc -zv zk03.example.local 2181
```

A successful TCP connection does not prove that ZooKeeper quorum is healthy. Check member status, quorum and logs.

## 18.10 Common Issues

| Issue | Possible Cause | Initial Check |
|---|---|---|
| NiFi not starting | Java or configuration issue | Bootstrap log |
| HTTPS unavailable | Certificate or port issue | TLS and listening port |
| Invalid SNI | Client hostname does not match certificate | SAN and URL |
| LDAP login failure | Bind, filter or trust issue | LDAP logs and LDAPS |
| Node disconnected | Cluster protocol or certificate issue | Cluster logs and firewall |
| ZooKeeper unavailable | Quorum or network issue | ZooKeeper logs |
| Disk full | Repository growth | `df -h` |
| High memory | Heap pressure or workload | JVM and GC logs |
| Flow not processing | Processor or connection issue | NiFi UI and application log |

---

# 19. Production Go-Live Checklist

## Infrastructure

- [ ] Ubuntu 24.04 LTS installed and patched.
- [ ] Java compatibility confirmed.
- [ ] DNS records configured.
- [ ] NTP configured and verified.
- [ ] CPU, RAM and storage approved.
- [ ] Dedicated NiFi service account created.
- [ ] Repository filesystems configured.
- [ ] Monitoring agent installed.

## NiFi Installation

- [ ] Official NiFi 2.13.0 binary downloaded.
- [ ] SHA-512 checksum verified.
- [ ] OpenPGP signature verified.
- [ ] NiFi installed under approved path.
- [ ] Sensitive properties key securely stored.
- [ ] HTTPS configured.
- [ ] Repository directories configured.
- [ ] Service startup and shutdown tested.
- [ ] Application logs reviewed.

## Active Directory and Security

- [ ] LDAPS connectivity tested.
- [ ] CA chain trusted.
- [ ] LDAP login tested.
- [ ] AD groups synchronized.
- [ ] Authorization policies configured.
- [ ] Least-privilege access validated.
- [ ] Administrator access restricted.
- [ ] Secrets excluded from Git.
- [ ] Certificates and private keys protected.

## Cluster

- [ ] Three NiFi nodes installed.
- [ ] ZooKeeper ensemble healthy.
- [ ] Cluster protocol configured securely.
- [ ] Node certificates validated.
- [ ] Cluster membership verified.
- [ ] Load balancer configured.
- [ ] Node failure and recovery tested.
- [ ] Local repository storage validated.

## Network

- [ ] Firewall matrix approved.
- [ ] Required application ports opened.
- [ ] Cluster ports restricted to cluster nodes.
- [ ] ZooKeeper ports restricted.
- [ ] LDAPS allowed from NiFi nodes.
- [ ] SSH restricted to approved hosts.
- [ ] External processor destinations documented.

## Monitoring and Operations

- [ ] Prometheus monitoring configured.
- [ ] Grafana dashboards configured.
- [ ] Alerts tested.
- [ ] Backup completed.
- [ ] Restore procedure tested.
- [ ] DR plan approved.
- [ ] CVE register reviewed.
- [ ] Upgrade procedure documented.
- [ ] Operational handover completed.

---

# 20. Official Documentation and References

Use official documentation as the source of truth for release-specific configuration.

| Reference | URL |
|---|---|
| Apache NiFi Downloads | https://nifi.apache.org/download/ |
| NiFi System Administrator Guide | https://nifi.apache.org/docs/nifi-docs/html/administration-guide.html |
| NiFi User Guide | https://nifi.apache.org/docs/nifi-docs/html/user-guide.html |
| NiFi Developer Guide | https://nifi.apache.org/docs/nifi-docs/html/developer-guide.html |
| NiFi Security Advisories | https://nifi.apache.org/documentation/security/ |
| Apache ZooKeeper Documentation | https://zookeeper.apache.org/doc/current/ |
| Ubuntu Server Documentation | https://documentation.ubuntu.com/server/ |
| Prometheus Documentation | https://prometheus.io/docs/ |
| Grafana Documentation | https://grafana.com/docs/ |

---

# 21. Document Information

| Item | Value |
|---|---|
| Document Name | Apache NiFi Production Deployment Guide |
| Apache NiFi Version | 2.13.0 |
| Operating System | Ubuntu Server 24.04 LTS |
| Java | 21, subject to release compatibility |
| Deployment Models | Standalone and Three-Node Cluster |
| Authentication | Active Directory / LDAP |
| Cluster Coordination | ZooKeeper |
| Monitoring | Prometheus / Grafana |
| Document Type | Production Deployment Reference |
| Review Frequency | Before deployment and major upgrades |

## 22. Disclaimer

This repository is an implementation reference. It does not replace:

- Official Apache documentation.
- Organization security standards.
- Network and firewall approvals.
- Certificate Authority procedures.
- Change management.
- Backup and disaster recovery standards.
- Vulnerability management requirements.

All production configuration changes must be reviewed, tested and approved before implementation.

---

**Apache NiFi Production Deployment – Ubuntu 24.04 LTS | NiFi 2.13.0 | Java 21**
