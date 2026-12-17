# Windows Server 2025 – Active Directory Lab

## Overview

A virtual Windows Server 2025 environment configured to practise core enterprise Windows infrastructure and domain administration.

The lab uses an Active Directory domain (`ad.lab`), two domain controllers and a Windows 11 domain-joined client.

## Environment

| System | Role | IP address |
|---|---|---|
| DC-01 | Primary domain controller, AD DS and DNS | 10.10.10.10 |
| DC-02 | Additional domain controller, AD DS and DNS | 10.10.10.11 |
| CLIENT-01 | Windows 11 domain-joined workstation | 10.10.10.20 |

**Domain:** `ad.lab`

**Virtualisation:** Oracle VirtualBox

## Configuration

The lab covers:

- Active Directory Domain Services and DNS
- Organisational units, user accounts and security groups
- Group Policy configuration and verification
- SMB file sharing and NTFS permissions
- PowerShell administration and Active Directory queries
- Additional domain controller deployment and replication

## Testing

Configuration and testing included:

- Active Directory replication checks
- DNS records and domain-controller discovery
- Group Policy application and security filtering
- User access to the SMB shared folder
- Domain-controller discovery with DC-01 offline

## Scope

This is a virtual learning environment rather than a production deployment. The shared folder is hosted on DC-01. Dedicated file servers and file-share redundancy were not implemented due to the resource limitations of my laptop.

**Project report:** [View PDF](https://raw.githubusercontent.com/mattwarren756-ai/windows-server-active-directory-lab/main/documentation/Windows_Server_2025_Active_Directory_Lab_Report.pdf)


