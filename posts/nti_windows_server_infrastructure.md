# Architecting a Fault-Tolerant Windows Server 2025 Enterprise Infrastructure

Designing an enterprise on-premises infrastructure requires balancing **high availability**, **centralized identity governance**, and **strict endpoint security**. In this project, I built a complete multi-server Windows Server 2025 environment (`nti.local`) from scratch on Microsoft Hyper-V—eliminating single points of failure across Active Directory, DNS, DHCP, Storage, and the Web tier.

---

## 1. Architecture & Virtual Infrastructure

The environment runs on an isolated virtual network (`172.16.1.0/24`, Gateway `172.16.1.1`) hosting six Generation-2 virtual machines across distinct infrastructure tiers:

* **Domain & Network Services:** `NSRDC1` (`172.16.1.10`) and `NSRDC2` (`172.16.1.11`)
* **Load-Balanced Web Tier:** `NSRWEB1` (`172.16.1.20`) and `NSRWEB2` (`172.16.1.21`) behind Virtual IP `172.16.1.50`
* **Headless Infrastructure Node:** `NSRCORE1` (`172.16.1.12` — Windows Server 2025 Server Core)
* **Enterprise Endpoint:** `NSRCL1` (Dynamic IP via DHCP Failover)

![Enterprise Infrastructure Architecture](assets/images/NTI-WinServer/01-Architecture.png)

All six virtual machines provisioned and running concurrently in Hyper-V Manager with dedicated static memory and vCPU allocations:

![Hyper-V Virtual Machines](assets/images/NTI-WinServer/02-HyperV-VMs.png)

---

## 2. Active Directory Domain Services (AD DS) & FSMO Governance

To ensure domain resilience, `NSRDC1` was promoted as the primary Domain Controller for the `nti.local` forest, followed by `NSRDC2` as an additional Domain Controller. Objects were structured into dedicated Organizational Units (`Developers`, `Servers`, `IT`, `Domain Controllers`) so Group Policies target workloads cleanly without impacting server infrastructure.

![ADUC Developers OU](assets/images/NTI-WinServer/03-ADUC-Developers.png)

![ADUC Servers OU](assets/images/NTI-WinServer/04-ADUC-Servers.png)

To distribute Flexible Single Master Operations (FSMO) responsibilities across domain controllers, the **Schema Master** role was transferred to `NSRDC2` and verified using `netdom query fsmo`:

![FSMO Role Verification](assets/images/NTI-WinServer/05-FSMO-SchemaMaster.png)

---

## 3. High-Availability Networking: DNS & DHCP Failover

Internal name resolution is managed by Active Directory-integrated DNS zones on both domain controllers, configured with external recursive forwarders (`8.8.8.8`) and static `A` records—including the `www` record pointing to the NLB cluster VIP (`172.16.1.50`).

![DNS Manager Forward Lookup Zone](assets/images/NTI-WinServer/06-DNS-Records.png)

For dynamic IP allocation, the `Cairo` DHCP scope (`172.16.1.100` – `172.16.1.200`, 20-day lease) was configured in a **50/50 Load Balance Failover** relationship between `NSRDC1` and `NSRDC2`. Client verification (`ipconfig /all` on `NSRCL1`) confirmed automatic IP leasing directly from the partner server (`172.16.1.11`) alongside redundant DNS server options:

![DHCP Scope Options](assets/images/NTI-WinServer/07-DHCP-Scope.png)

![Client DHCP Lease Verification](assets/images/NTI-WinServer/08-Client-DHCP-Lease.png)

---

## 4. Resilient Storage: Software RAID-5 & iSCSI SAN

To provide fault-tolerant shared storage for the web tier, three additional virtual hard disks were attached to `NSRDC2` and initialized into a dynamic **RAID-5 Volume (`E:`)** capable of surviving a single-disk failure without data loss.

![Hyper-V RAID Virtual Disks](assets/images/NTI-WinServer/09-HyperV-RAID-Disks.png)

![RAID-5 Volume in Disk Management](assets/images/NTI-WinServer/10-RAID5-Volume.png)

Using the **iSCSI Target Server** role on `NSRDC2`, dedicated virtual disks (`HDD1.vhdx` and `HDD2.vhdx`) were carved out of the RAID-5 array and mapped via IQN initiator restrictions to `NSRWEB1` and `NSRWEB2`, appearing as local block storage (`R:`) on the web nodes:

![iSCSI Virtual Disks and Targets](assets/images/NTI-WinServer/11-iSCSI-Targets.png)

![iSCSI Initiator Disk on NSRWEB2](assets/images/NTI-WinServer/12-WEB2-iSCSI-Disk.png)

---

## 5. Web Tier High Availability: IIS & Network Load Balancing (NLB)

Both `NSRWEB1` and `NSRWEB2` run Internet Information Services (IIS) and are joined into a **Multicast Network Load Balancing (NLB)** cluster under `www.nti.local` (`172.16.1.50`). Traffic on TCP Port 80 is distributed across both nodes with host priorities (`1` and `2`) to prevent service disruption during node maintenance or failure.

![Network Load Balancing Manager](assets/images/NTI-WinServer/13-NLB-Cluster.png)

![IIS Manager on NSRWEB2](assets/images/NTI-WinServer/14-IIS-Manager.png)

Testing `http://www.nti.local` from the client workstation demonstrated active request distribution across both backend web servers:

![Web Server 1 Response](assets/images/NTI-WinServer/15-Web1-Test.png)

![Web Server 2 Response](assets/images/NTI-WinServer/16-Web2-Test.png)

---

## 6. Security Hardening, FGPP & Group Policy Governance

### Fine-Grained Password Policy (FGPP)
While the Default Domain Policy enforces an 8-character minimum password length and 12-password history across standard users, privileged developer accounts require stricter controls. Using Active Directory Administrative Center (ADAC), a dedicated Password Settings Object (`MostafaPassPolicy`, Precedence `10`) was applied directly to `Mostafa`, enforcing a **14-character minimum length**, **24-password history**, and a **30-day maximum age**:

![Fine-Grained Password Policy](assets/images/NTI-WinServer/17-FGPP-Mostafa.png)

![Forced Password Change at Logon](assets/images/NTI-WinServer/18-Mostafa-Password-Change.png)

### Centralized Workspace & Storage Governance (GPO & FSRM)
For the `Developers` OU, a unified Group Policy (`Dev-Folder-Redirection-DriveMap`) automatically redirects user `Documents` to `\\NSRDC1\Docs\%USERNAME%` with exclusive user ownership and maps the shared `\\NSRDC1\Dev` repository as network drive **`W:`**. Furthermore, **File Server Resource Manager (FSRM)** active file screening blocks executable and script payloads (`*.exe`, `*.ps1`) from being written to shared directories.

![GPMC Folder Redirection Settings](assets/images/NTI-WinServer/19-GPMC-FolderRedirection.png)

![Dev Folder Share Permissions](assets/images/NTI-WinServer/20-Share-Permissions.png)

![Mapped Network Drive W on Client](assets/images/NTI-WinServer/21-Client-MappedDrive.png)

Cross-user folder isolation verified on the client—attempting to access another developer's redirected folder is immediately denied by NTFS/share permissions:

![Folder Access Isolation Test](assets/images/NTI-WinServer/22-Folder-Isolation-Test.png)

### Endpoint Lockdown & Legal Logon Banner
To harden endpoints against unauthorized modifications and removable media threats, domain-wide and OU-scoped GPOs disable all USB removable storage classes, restrict Registry Editor (`regedit`) access for developers (with granular delegation exceptions), and display a mandatory security notice prior to authentication:

![Registry Editing Disabled GPO](assets/images/NTI-WinServer/23-Registry-Blocked.png)

![Authorized Access Only Logon Banner](assets/images/NTI-WinServer/24-Logon-Banner.png)

---

## 7. Future Scalability: Windows Server Core Deployment

To prepare the infrastructure for low-overhead, reduced-attack-surface workloads, `NSRCORE1` (Windows Server 2025 Server Core) was configured via `sconfig` and joined to `nti.local`. Domain-level Group Policies immediately propagated to the headless server upon reboot:

![Server Core Domain Integration](assets/images/NTI-WinServer/25-Server-Core-Domain.png)

---

## 8. Production-Readiness Recommendations

To evolve this lab architecture into a full production enterprise deployment, the following enhancements are recommended:
1. **Enforce HTTPS via AD CS:** Deploy an internal Public Key Infrastructure (PKI) to issue SSL/TLS certificates for `www.nti.local`, eliminating cleartext HTTP traffic.
2. **Windows Admin Center (WAC):** Implement a centralized browser-based management gateway to administer and monitor GUI and Server Core nodes (`NSRCORE1`) without relying solely on CLI/MMC tools.
3. **Windows LAPS:** Automate local administrator password randomization and rotation across all domain-joined endpoints to mitigate lateral movement risks.
4. **DFS Replication:** Replicate `Docs` and `Dev` shares across both `NSRDC1` and `NSRDC2` so user storage remains continuously available even during single-server maintenance.
5. **Centralized Backup & WEF Monitoring:** Pair hardware RAID-5 with scheduled Windows Server Backups (protecting against accidental deletion or ransomware) and Windows Event Forwarding (WEF) for proactive security alerting.
