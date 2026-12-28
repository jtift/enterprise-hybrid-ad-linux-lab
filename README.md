# Enterprise Hybrid Active Directory, PKI & Linux Infrastructure Lab

An end-to-end, multi-OS enterprise network built from scratch in Oracle VirtualBox to simulate corporate identity management, role-based access control (RBAC), public key infrastructure (PKI), automated DHCP/DNS, endpoint hardening, and containerized Linux services behind an HTTPS reverse proxy.

---

## Architecture Overview

All three virtual machines communicate over a dedicated private subnet (`LabNet`: `192.168.10.0/24`) with `DC01` serving as the authoritative Domain Controller, DNS server, DHCP server, and Enterprise Root Certificate Authority.

```mermaid
graph TD
    subgraph LabNet["LabNet (192.168.10.0/24)"]
        GW["VirtualBox NAT Gateway<br/>192.168.10.1"]
        
        DC01["<b>DC01 (Windows Server)</b><br/>192.168.10.10 (Static)<br/>• Active Directory DS (lab.local)<br/>• DNS + External Forwarders<br/>• Windows DHCP + Dynamic DNS<br/>• Enterprise Root CA (AD CS)<br/>• SMB File Shares + ABE + LAPS"]
        
        CLIENT01["<b>CLIENT01 (Windows 11 Education)</b><br/>192.168.10.100 (DHCP Lease)<br/>• Domain-Joined Workstation<br/>• Enforces Computer & User GPOs<br/>• Auto-Mapped S: Network Drive<br/>• Trusts Internal Root CA"]
        
        LINUX01["<b>LINUX01 (Ubuntu Server)</b><br/>192.168.10.20 (Static)<br/>• Domain-Joined via realmd / sssd<br/>• AD Group sudo Mapping<br/>• Nginx Multi-SAN HTTPS Proxy<br/>• Docker: Intranet, Uptime Kuma v2, Portainer"]
    end

    CLIENT01 <-->|"AD Auth, GPO, DNS, DHCP, SMB, LAPS"| DC01
    LINUX01 <-->|"Kerberos/LDAP Auth, DNS"| DC01
    CLIENT01 -->|"HTTPS (Port 443) w/ Trusted SAN Cert"| LINUX01
    DC01 -->|"External DNS Forwarders (1.1.1.1 / 8.8.8.8)"| GW
```

---

## Infrastructure Inventory

| Hostname | Operating System | IP Address | Role & Key Services |
| :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server (Desktop Experience) | `192.168.10.10` *(Static)* | AD DS (`lab.local`), DNS, DHCP (`192.168.10.100–.199`), AD CS (`lab-DC01-CA`), SMB/NTFS Shares, GPO, Windows LAPS |
| **`LINUX01`** | Ubuntu Server | `192.168.10.20` *(Static)* | Domain-joined (`realmd`/`sssd`), Docker Engine, Nginx Reverse Proxy (`HTTPS/443`), Uptime Kuma v2, Portainer CE |
| **`CLIENT01`** | Windows 11 Education | `192.168.10.100` *(DHCP)* | Domain-joined client, GPO enforcement, LAPS-managed local admin, Edge browser testing internal PKI |

---

## Core Capabilities Implemented

* **Active Directory & RBAC:** Structured Organizational Units under `Corp` (`Users`, `Workstations`, `Groups`), role-based Security Groups (`SG-IT-Admins`, `SG-Standard-Users`), and an SMB share (`\\DC01\CompanyShare`) secured with NTFS permissions and **Access-Based Enumeration (ABE)**.
* **Group Policy & Endpoint Hardening:** Automated `S:` drive mapping, pre-logon legal banner, Control Panel lockdown for standard users, centralized Windows Defender Firewall rules, AutoPlay restrictions, and **Windows LAPS** local Administrator password rotation stored in Active Directory.
* **DNS & DHCP Automation:** Authoritative AD-integrated DNS with external forwarders (`1.1.1.1`, `8.8.8.8`) and Windows Server DHCP (`192.168.10.100–.199`) with Dynamic DNS A/PTR registration.
* **Internal PKI & Linux Integration:** Enterprise Root CA (`lab-DC01-CA`) issuing multi-domain SAN certificates to an Nginx reverse proxy on `LINUX01` (`intranet.lab.local`, `status.lab.local`, `docker.lab.local`), with Ubuntu joined to `lab.local` via `realmd`/`sssd` and AD group `sudo` mapping.

---

## Screenshots

### Active Directory & GPOs
![Active Directory OUs and Users](images/ad-users-ous.png)
![Group Policy Firewall Rules](images/gpo-firewall.png)

### Monitoring, Containers & HTTPS
![Uptime Kuma Dashboard](images/uptime-kuma-green.png)
![Portainer Running Containers](images/portainer-containers.png)
![LAB.LOCAL Intranet Portal](images/intranet-portal.png)
