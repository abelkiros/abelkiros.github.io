---
layout: page
title: Projects and Homelab
icon: fas fa-server
order: 1
description: "Abel Kiros's Home SOC Lab roadmap, current homelab builds and earlier security projects."
---

## Home SOC Lab

Building a segmented home infrastructure for systems administration and security practice.

| Phase                               | Status      |
| ----------------------------------- | ----------- |
| Network foundation                  | Complete    |
| Lab isolation and firewall policies | Complete    |
| IoT and guest Wi-Fi isolation       | Complete    |
| Proxmox hypervisor                  | Complete    |
| Active Directory                    | In progress |
| Wazuh SIEM                          | Planned     |
| Attack simulation and detection     | Planned     |
| Vulnerability management            | Planned     |

[Read the build journal](/posts/building-my-home-soc/) for the network design, isolation tests and hardware changes.

## TrueNAS storage · In progress

I installed TrueNAS on Proxmox with 8 GB of RAM and attached a 1 TB external drive. The web interface is working. A duplicate disk serial-number error is blocking ZFS pool creation.

[Read the deployment and troubleshooting notes](/posts/truenas-on-proxmox/)

## Windows domain · In progress

The Windows Server VM is running Active Directory, and the Windows client VM is ready. Next I'll join the client to the domain, organize departments, servers, admins and workstations into organizational units, and separate daily accounts from administrative ones.

I plan to use role-based groups and Group Policy for password and lockout rules, screen locking and local privileges. I'll enable audit, PowerShell and command-line logging. Two planned Python tools will handle CSV user provisioning and read-only reports on stale accounts, non-expiring passwords and admin group membership.

## Security monitoring · Planned

1. Collect searchable logs from the domain controller and client with Wazuh agents.
2. Use an isolated Kali VM and lab-only test accounts to evaluate detection rules, a dashboard and Wazuh active response.
3. Use Nessus to prioritize findings, track remediation and verify fixes with a second scan.

## Completed projects

These earlier standalone labs are separate from the current Home SOC roadmap.

### [Azure Sentinel SIEM honeypot](https://medium.com/@abelkiros/sentinel-siem-honeypot-lab-w-microsoft-azure-62ddbf96a06e)

Built a custom PowerShell script to extract metadata from Windows Event Viewer, forwarded it to a third-party API for geolocation enrichment, and ingested the custom logs into Log Analytics Workspace. Built a Microsoft Sentinel workbook to visualize global RDP brute-force attack data on a world map.

### [Nessus vulnerability management](https://medium.com/@abelkiros/vulnerability-management-home-lab-using-nessus-791e3a5e8c82)

Installed and configured Nessus Essentials to perform credentialed vulnerability scans against Windows 10 hosts. Implemented the full vulnerability management lifecycle on sandbox networks: Discover, Prioritize, Assess, Report, Remediate, Verify.

### [Active Directory and PowerShell automation](https://medium.com/@abelkiros/how-to-set-up-active-directory-using-oracle-virtualbox-and-automate-adding-users-with-powershell-104efac1c9f6)

Configured a Domain Controller on a Windows Server 2019 VM, performed AD administration with PowerShell scripts to automate provisioning and deprovisioning of user accounts, and set up Remote Access Server (RAS) features for NAT/PAT alongside Windows DNS/DHCP services.

### [Mining rig homelab](https://medium.com/@abelkiros/home-lab-running-crypto-mining-rig-8baee9abc54e)

Designed and built a 4-GPU mining rig, achieving a 25% higher hash rate through optimized hardware selection and system configuration. Implemented custom cooling solutions that reduced thermal issues by 30%. Generated approximately $300/week in Bitcoin at peak. I called the writeup "How to Turn Your Electric Bill into a Mortgage Payment."

### [Python Caesar cipher](https://github.com/abelkiros/Caesar-Cipher)

Python implementation of the Caesar cipher for text encryption and decryption. Applied fundamental cryptography principles to create a functional substitution cipher with brute-force decoding. My on-ramp into hands-on crypto.
