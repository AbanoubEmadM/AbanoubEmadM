# Abanoub Emad Makrem

<p align="center">
  <img src="assets/profile-banner.png" width="100%" alt="IT Infrastructure | System Administration | Network Engineering"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/IT_Infrastructure-2563EB?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/System_Administration-0891B2?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Networking-0EA5E9?style=for-the-badge"/>
</p>

### About Me

IT student at the Faculty of Computers and Artificial Intelligence, Cairo University, interested in IT infrastructure, system administration, and enterprise networking.

I focus on building practical labs that simulate real-world IT environments, developing my technical skills through implementation, troubleshooting, and documentation.

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,redhat,windows,bash,git,github,azure,vscode&theme=dark" alt="Technical skills"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RHEL_9-EE0000?style=flat-square&logo=redhat&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cisco-049FD9?style=flat-square&logo=cisco&logoColor=white"/>
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=flat-square&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white"/>
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=flat-square&logo=virtualbox&logoColor=white"/>
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white"/>
  <img src="https://img.shields.io/badge/CCNA-In_Progress-2563EB?style=flat-square"/>
</p>

---

## Featured Projects

### 01. RHEL 9 – Server Hardening & Web Operations Lab

<p>
  <img src="https://img.shields.io/badge/RHEL_9-EE0000?style=flat-square&logo=redhat&logoColor=white"/>
  <img src="https://img.shields.io/badge/OpenSSH-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/SELinux_%26_firewalld-0891B2?style=flat-square"/>
  <img src="https://img.shields.io/badge/Apache_httpd-0EA5E9?style=flat-square"/>
  <img src="https://img.shields.io/badge/RBAC-2563EB?style=flat-square"/>
</p>

A production-aligned Red Hat Enterprise Linux 9 server build (`rhel-server01`) focused on host hardening, network isolation, verified backups, and least-privilege service delegation.

**Key Implementations**
- Network isolation on a dedicated internal subnet (`10.10.10.0/24`) with persistent `firewalld` zone policies.
- Identity and Role-Based Access Control (RBAC) separating DevOps and Developer privileges.
- Modular OpenSSH hardening (`/etc/ssh/sshd_config.d/`) enforcing key-only authentication and disabling root and password login.
- Automated backup and integrity verification pipeline using `tar`, `sha256sum`, and `rsync --delete`.
- Apache (`httpd`) web service deployment with verified SELinux (`httpd_sys_content_t`) contexts.
- Scoped `sudo` delegation (`/etc/sudoers.d/`) validated via `visudo -cf` for granular service control.

**Verification:** `HTTP 200 OK` reachability over `10.10.10.10`, active `sshd -T` policy enforcement, checksum validation, and positive/negative `sudo` boundary testing logged in `/var/log/secure`.

[View Project Repository →](https://github.com/AbanoubEmadM/rhel9-enterprise-server-capstone)

---

### 02. Windows Server – Active Directory & Group Policy Lab

<p>
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=flat-square&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square"/>
  <img src="https://img.shields.io/badge/GPO-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/RBAC-0891B2?style=flat-square"/>
</p>

A hands-on Windows Server infrastructure lab simulating a multi-department enterprise environment.

**Key Implementations**
- Active Directory Domain Services (AD DS).
- Organizational Units and Security Groups.
- Role-Based Access Control (RBAC).
- Group Policy Objects and Security Filtering.
- Endpoint Hardening and USB Storage Restrictions.
- Centralized Workstation Management.
- Group Policy Verification and Troubleshooting.

[View Project Repository →](https://github.com/AbanoubEmadM/Windows-Server-AD-GPO-Lab)

---

### 03. NexaTech Solutions – Medium Enterprise Network Design

<p>
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-049FD9?style=flat-square&logo=cisco&logoColor=white"/>
  <img src="https://img.shields.io/badge/VLANs-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/EtherChannel-0891B2?style=flat-square"/>
  <img src="https://img.shields.io/badge/Rapid_PVST%2B-0EA5E9?style=flat-square"/>
</p>

Designed and implemented a scalable two-tier enterprise network architecture for a fictional company with 170 employees and projected growth to 250 employees.

**Key Implementations**
- Two-tier hierarchical architecture (Access & Distribution).
- Six Layer 2 access switches and two distribution switches.
- Seven departmental VLANs.
- VLSM and IPv4 subnetting.
- IEEE 802.1Q trunking.
- EtherChannel between distribution switches.
- Rapid PVST+ and Root Bridge configuration.
- Redundant access-layer uplinks.
- PortFast and BPDU Guard.
- Layer 3 Switching and Inter-VLAN Routing using SVIs.

**Verification:** VLAN connectivity, EtherChannel operation, STP behavior, redundant uplink failover, and inter-VLAN communication.

[View Project Repository →](https://github.com/AbanoubEmadM/Enterprise-Network-Design-Labs)

---

## Currently Learning

<p>
  <img src="https://img.shields.io/badge/CCNA-In_Progress-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Windows_Server-Studying-0078D4?style=flat-square"/>
  <img src="https://img.shields.io/badge/RHEL-Linux_Administration-EE0000?style=flat-square"/>
  <img src="https://img.shields.io/badge/Cloud-AWS_%26_Azure_Fundamentals-0EA5E9?style=flat-square"/>
</p>

- Cisco networking and enterprise infrastructure.
- Windows Server Administration.
- Red Hat Enterprise Linux.
- Cloud Infrastructure and DevOps Fundamentals.

---

## Ask Me About

- Linux System Administration & Server Hardening.
- Windows Server and Active Directory.
- Group Policy Management.
- Network Design and Subnetting.
- VLANs and Inter-VLAN Routing.
- EtherChannel and Spanning Tree Protocol.

---

## GitHub Statistics

<p align="center">
  <img
    src="https://github-stats-extended.vercel.app/api?username=AbanoubEmadM&show_icons=true&theme=tokyonight&hide_border=true"
    alt="GitHub Stats"
    height="170"
  />
  <img
    src="https://github-stats-extended.vercel.app/api/top-langs/?username=AbanoubEmadM&layout=compact&theme=tokyonight&hide_border=true"
    alt="Top Languages"
    height="170"
  />
</p>

<p align="center">
  <img
    src="https://github-readme-streak-stats.herokuapp.com/?user=AbanoubEmadM&theme=tokyonight&hide_border=true"
    alt="GitHub Streak"
  />
</p>

## Connect With Me

<p align="center">
  <a href="https://github.com/AbanoubEmadM">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/abanoub-emad-11b39717b">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:AbanoubEmadMakrem@outlook.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

<p align="center">
  <a href="https://abanoub-emad.vercel.app/">Portfolio Website</a>
</p>

---

<p align="center">
  <i>"The best way to learn infrastructure is to build it, break it, troubleshoot it, and document it."</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Thanks_for_visiting-2563EB?style=for-the-badge"/>
</p>
