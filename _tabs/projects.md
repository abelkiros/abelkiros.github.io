---
layout: page
title: Projects
icon: fas fa-server
order: 1
---

## Home SOC Lab

Building a segmented home infrastructure for systems administration and security practice.

| Phase | Status |
| --- | --- |
| Network foundation | Complete |
| Lab isolation and firewall policies | Complete |
| IoT and guest Wi-Fi isolation | Complete |
| Proxmox hypervisor | Complete |
| Active Directory | In progress |
| Wazuh SIEM | Planned |
| Attack simulation and detection | Planned |
| Vulnerability management | Planned |

[Read the build notes](/posts/building-my-home-soc/) for the network design, isolation tests and hardware changes.

## TrueNAS storage · Working

I installed TrueNAS on Proxmox with 8 GB of RAM and attached a 1 TB external drive. A duplicate disk serial-number error blocked ZFS pool creation at first. I fixed it by giving each disk its own serial, and the pool and SMB share are now working.

[Read the deployment notes](/posts/truenas-on-proxmox/) · [Read how I fixed it](/posts/truenas-on-proxmox-fixed/)

## Windows domain · In progress

The Windows Server VM is running Active Directory, and the Windows client VM is ready. Next I'll join the client to the domain, organize departments, servers, admins and workstations into organizational units, and separate daily accounts from administrative ones.

I plan to use role-based groups and Group Policy for password and lockout rules, screen locking and local privileges. I'll enable audit, PowerShell and command-line logging. Two planned Python tools will handle CSV user provisioning and read-only reports on stale accounts, non-expiring passwords and admin group membership.

## Security monitoring · Planned

1. Collect searchable logs from the domain controller and client with Wazuh agents.
2. Use an isolated Kali VM and lab-only test accounts to evaluate detection rules, a dashboard and Wazuh active response.
3. Use Nessus to prioritize findings, track remediation and verify fixes with a second scan.

## Earlier lab

### [Active Directory and PowerShell automation](/posts/active-directory-homelab/)

Configured a Domain Controller on a Windows Server 2019 VM, performed AD administration with PowerShell scripts to automate provisioning of user accounts, and set up Remote Access Server (RAS) features for NAT/PAT alongside Windows DNS/DHCP services.

## Project repos

My [homelab repo](https://github.com/abelkiros/homelab) covers Phase 1: network segmentation, Proxmox, TrueNAS and Tailscale. The write-ups are in the [Homelab Journey](/journal/).
