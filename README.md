# Cybersecurity Homelab

A hands-on virtual lab where I build, attack, and defend my own machines. I'm documenting every step as I go, including the setup, the mistakes, and what I learn along the way.

## Overview

I built this lab to get practical experience with the tools and workflows used in real security work. It runs entirely on my own computer using virtual machines, so I can safely practice offensive and defensive techniques without touching any real systems.

The lab is built in three stages: setting up the hypervisor and VMs, configuring an isolated internal network, and running a full attack simulation from reconnaissance to post-exploitation.

## Lab Goals

- Build an isolated environment where I can safely run attacks against machines I own
- Practice offensive techniques from an attacker's perspective using Kali Linux
- Document everything clearly enough that someone else could rebuild the lab

## Lab Architecture

| Machine | Role | OS | Resources |
|---|---|---|---|
| Host | Runs the lab | Windows | [1 CPU / 4 GB RAM] |
| HomeLab | Target machine | Windows 10 (64-bit) | 4 GB RAM, 50 GB disk |
| Kali Linux | Attacker machine | Kali Linux 2026.3 | 2 GB RAM, 2 CPUs, 80 GB disk |

Both VMs run in Oracle VirtualBox. Network design is covered in a later chapter.

## Tools Used

| Tool | Purpose |
|---|---|
| Oracle VirtualBox 7.2.24 | Hypervisor |
| Windows 10 22H2 | Target machine |
| Kali Linux 2026.3 | Penetration testing platform |
| PowerShell (`Get-FileHash`) | Verifying download integrity |

## Skills Demonstrated

- **Virtualization & Lab Design:** Building and isolating multi-VM test environments safely
- **Network Segmentation:** Designing private internal networks and managing static IP addressing
- **Reconnaissance & Enumeration:** Identifying live hosts, open ports, and exposed services
- **Offensive Security Fundamentals:** Simulating payload delivery, reverse shell access, and basic host enumeration
- **Verification & Troubleshooting:** Validating network connectivity and active sessions from both attacker and target sides
- **Technical Documentation:** Writing clear, reproducible walkthroughs with honest notes on lab limitations  

## Chapters

| # | Chapter | Description |
| --- | --- | --- |
| 1 | [Homelab Setup](01-homelab-setup.md) | Installing VirtualBox, verifying the download, and building the Windows 10 and Kali Linux VMs |
| 2 | [Network Configuration](02-Network%20Configuration.md) | Comparing VirtualBox network modes and isolating Kali and Windows 10 on a static Internal Network (`labtest`) |
| 3 | [Simulating an Attack](03-Simulating%20an%20Attack.md) | Running a full attack chain from Nmap reconnaissance to payload delivery, exploitation, and post-exploitation |

## Disclaimer

Everything here is done in an isolated lab on machines I own. Don't use these techniques against systems you don't have permission to test.
