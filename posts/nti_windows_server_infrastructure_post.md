---
title: Architecting a Fault-Tolerant Windows Server 2025 Enterprise Infrastructure
date: Dec 10, 2026
category: Systems
description: Engineering a multi-tier Windows Server 2025 environment on Hyper-V with redundant AD DS, FSMO migration, DHCP Failover, RAID-5 iSCSI storage, IIS NLB clustering, FGPP, and GPO/FSRM governance.
---
Building an enterprise-grade on-premises environment requires eliminating single points of failure while enforcing strict identity, storage, and endpoint governance. I architected and deployed a multi-tier **Windows Server 2025** infrastructure (`nti.local`) from the ground up on **Microsoft Hyper-V**, integrating redundant directory services, load-balanced networking, fault-tolerant iSCSI block storage, and granular Group Policy enforcement.

---

## 1. Network Topology & Virtualized Compute Layer

To simulate a segmented corporate network (`172.16.1.0/24`, Default Gateway `172.16.1.1`), I provisioned six Generation-2 virtual machines on an isolated Hyper-V virtual switch with dedicated static compute and memory allocations:

* **Directory & Network Core:** `NSRDC1` (`172.16.1.10`) and `NSRDC2` (`172.16.1.11`)
* **Load-Balanced Web Tier:** `NSRWEB1` (`172.16.1.20`) and `NSRWEB2` (`172.16.1.21`) fronted by Virtual IP `172.16.1.50`
* **Headless Infrastructure Node:** `NSRCORE1` (`172.16.1.12` — Windows Server 2025 Server Core)
* **Enterprise Workstation:** `NSRCL1` (Dynamically addressed via DHCP Failover)

![Enterprise Infrastructure Architecture](assets/images/NTI-WinServer/01-Architecture.png)

![Hyper-V Virtual Machines](assets/images/NTI-WinServer/02-HyperV-VMs.png)

---

## 2. Active Directory Domain Services (AD DS) & FSMO Role Distribution

To guarantee authentication resilience across the `nti.local` forest, I promoted `NSRDC1` as the primary Domain Controller and engineered `NSRDC2` as an additional Domain Controller, establishing automatic multi-master directory replication. 

Rather than leaving accounts in default containers, I segmented identities and computer objects into purpose-built Organizational Units (`Developers`, `Servers`, `IT`, and `Domain Controllers`). This structural separation ensures user-targeted security policies apply strictly to workstation workloads without risking administrative lockouts or policy conflicts on backend servers.

![ADUC Developers OU](assets/images/NTI-WinServer/03-ADUC-Developers.png)

![ADUC Servers OU](assets/images/NTI-WinServer/04-ADUC-Servers.png)

To balance Flexible Single Master Operations (FSMO) authority and prevent role concentration on a single host, I registered the Active Directory Schema snap-in and migrated the **Schema Master** role to `NSRDC2`, leaving the Domain Naming Master, PDC Emulator, RID Master, and Infrastructure Master distributed on `NSRDC1`.

![FSMO Role Verification](assets/images/NTI-WinServer/05-FSMO-SchemaMaster.png)

---

## 3. High-Availability Name Resolution & DHCP Failover

I configured Active Directory-integrated DNS zones across both domain controllers for automatic zone replication, routing external queries through recursive forwarders (`8.8.8.8`) while maintaining static `A` records for all infrastructure hosts—including the `www` record resolving to the NLB Cluster Virtual IP (`172.16.1.50`).

![DNS Manager Forward Lookup Zone](assets/images/NTI-WinServer/06-DNS-Records.png)

To eliminate IP allocation downtime, I configured the `Cairo` DHCP scope (`172.16.1.100` – `172.16.1.200`, 20-day lease duration) and established a **50/50 Load Balance Failover** relationship between `NSRDC1` and `NSRDC2`. When `NSRCL1` requested an address, the failover partner (`172.16.1.11`) seamlessly leased `172.16.1.100` along with redundant DNS options (`172.16.1.10` and `172.16.1.11`), confirming zero service interruption during single-server outages.

![DHCP Scope Options](assets/images/NTI-WinServer/07-DHCP-Scope.png)

![Client DHCP Lease Verification](assets/images/NTI-WinServer/08-Client-DHCP-Lease.png)

---

## 4. Fault-Tolerant Storage: Software RAID-5 & iSCSI SAN

To protect web-tier data against physical disk failure, I attached three 20 GB virtual disks to `NSRDC2` and engineered a dynamic **RAID-5 Volume (`E:`)** yielding ~40 GB of parity-protected storage capable of surviving a single-drive loss without downtime.

![Hyper-V RAID Virtual Disks](assets/images/NTI-WinServer/09-HyperV-RAID-Disks.png)

![RAID-5 Volume in Disk Management](assets/images/NTI-WinServer/10-RAID5-Volume.png)

Leveraging the **iSCSI Target Server** role on `NSRDC2`, I carved dedicated 5 GB virtual disks (`HDD1.vhdx` and `HDD2.vhdx`) out of the RAID-5 array and bound each target strictly to its respective web node's IQN initiator (`nsrweb1.nti.local` and `nsrweb2.nti.local`). On the web servers, I established persistent iSCSI Initiator sessions and formatted the block volumes (`R:`), decoupling application storage from local OS disks.

![iSCSI Virtual Disks and Targets](assets/images/NTI-WinServer/11-iSCSI-Targets.png)

![iSCSI Initiator Disk on NSRWEB2](assets/images/NTI-WinServer/12-WEB2-iSCSI-Disk.png)

---

## 5. Load-Balanced Web Tier: IIS & Multicast NLB Clustering

I deployed Internet Information Services (IIS) on both `NSRWEB1` and `NSRWEB2` and converged them into a **Network Load Balancing (NLB)** cluster bound to `www.nti.local` (`172.16.1.50`). Operating the cluster in **Multicast mode** with TCP Port 80 filtering rules and distinct host priorities (`1` and `2`) prevented switch port flooding while ensuring continuous web availability.

![Network Load Balancing Manager](assets/images/NTI-WinServer/13-NLB-Cluster.png)

![IIS Manager on NSRWEB2](assets/images/NTI-WinServer/14-IIS-Manager.png)

Validating `http://www.nti.local` from `NSRCL1` confirmed active traffic distribution across both backend nodes, proving automatic failover capability if either web server is taken offline for maintenance.

![Web Server 1 Response](assets/images/NTI-WinServer/15-Web1-Test.png)

![Web Server 2 Response](assets/images/NTI-WinServer/16-Web2-Test.png)

---

## 6. Identity Hardening, FGPP & Group Policy Governance

### Tiered Credential Security with FGPP
While the Default Domain Policy enforces an 8-character minimum length, 12-password history, and 60-day maximum age across general users, high-privilege developer accounts require stronger protection against brute-force and credential-reuse attacks. Through Active Directory Administrative Center (ADAC), I engineered a dedicated Fine-Grained Password Policy (`MostafaPassPolicy`, Precedence `10`) overriding the domain baseline for `Mostafa`—enforcing a **14-character minimum length**, **24-password history**, and a **30-day rotation cycle**, validated via mandatory password reset at logon.

![Fine-Grained Password Policy](assets/images/NTI-WinServer/17-FGPP-Mostafa.png)

![Forced Password Change at Logon](assets/images/NTI-WinServer/18-Mostafa-Password-Change.png)

### Centralized Workspace & Storage Screening (GPO & FSRM)
To centralize developer data on redundant server storage and simplify backups, I authored the `Dev-Folder-Redirection-DriveMap` GPO for the `Developers` OU. This policy redirects user `Documents` folders to `\\NSRDC1\Docs\%USERNAME%\Documents` with exclusive user ownership and automatically maps the shared `\\NSRDC1\Dev` repository as drive **`W:`** upon login. In parallel, I configured **File Server Resource Manager (FSRM)** active file screening on `C:\Docs` to block unauthorized `*.exe` and `*.ps1` payloads at the storage layer.

![GPMC Folder Redirection Settings](assets/images/NTI-WinServer/19-GPMC-FolderRedirection.png)

![Dev Folder Share Permissions](assets/images/NTI-WinServer/20-Share-Permissions.png)

![Mapped Network Drive W on Client](assets/images/NTI-WinServer/21-Client-MappedDrive.png)

Cross-user access testing on `NSRCL1` confirmed strict NTFS and share-level isolation: attempting to modify files inside another developer's redirected directory immediately triggers an `Access Denied` block.

![Folder Access Isolation Test](assets/images/NTI-WinServer/22-Folder-Isolation-Test.png)

### Endpoint Lockdown & Pre-Logon Compliance
To harden endpoints against configuration tampering and removable media data exfiltration, I enforced domain-wide and OU-scoped policies that:
* **Disable Registry Editing (`regedit`)** across the `Developers` OU (`Block-Registry`), utilizing granular security delegation (`Deny Apply Group Policy`) to carve out administrative exceptions where required.
* **Block All Removable Storage Classes** at the domain root (`Block-USB-Devices`) to neutralize USB-borne malware and unauthorized data transfers.
* **Enforce a Legal Logon Notice** (`Authorized Access Only`) prior to authentication across every domain-joined machine.

![Registry Editing Disabled GPO](assets/images/NTI-WinServer/23-Registry-Blocked.png)

![Authorized Access Only Logon Banner](assets/images/NTI-WinServer/24-Logon-Banner.png)

---

## 7. Attack-Surface Reduction: Windows Server Core Deployment

To prepare the infrastructure for lightweight, minimal-footprint workloads, I deployed `NSRCORE1` running **Windows Server 2025 Server Core**, configured its static network stack (`172.16.1.12/24`) via `sconfig`, and joined it to `nti.local`. Domain-level Group Policies propagated immediately to the headless node, confirming unified governance across both GUI and Core server tiers.

![Server Core Domain Integration](assets/images/NTI-WinServer/25-Server-Core-Domain.png)

---

## 8. Architectural Roadmap for Production Readiness

To evolve this deployment into a zero-trust production environment, the next engineering phase targets five upgrades:
1. **Enforce HTTPS via AD CS:** Deploy an internal Public Key Infrastructure (PKI) to issue SSL/TLS certificates for `www.nti.local`, eliminating plaintext HTTP traffic across the NLB tier.
2. **Windows Admin Center (WAC):** Centralize browser-based management and performance telemetry for GUI and headless Server Core (`NSRCORE1`) nodes from a single control plane.
3. **Windows LAPS:** Automate local administrator password randomization and rotation across all endpoints in Active Directory to eliminate lateral movement vectors.
4. **DFS Replication:** Replicate `Docs` and `Dev` shares across both `NSRDC1` and `NSRDC2` to remove single-server storage dependencies.
5. **Scheduled Backups & Windows Event Forwarding (WEF):** Pair hardware RAID-5 redundancy with automated Windows Server Backups (mitigating ransomware and accidental deletion) alongside centralized security log forwarding.
