# Cybersecurity Homelab

A hands-on virtual lab where I build, attack, and defend my own machines. I'm documenting every step as I go, including the setup, the mistakes, and what I learn along the way.

## Overview

I built this lab to get practical experience with the tools and workflows used in real security work. It runs entirely on my own computer using virtual machines, so I can safely practice offensive and defensive techniques without touching any real systems.

The lab is built in stages. I start with the foundation (hypervisor and VMs) and add networking, logging, and attack simulation on top of it.

## Lab Goals

- Build an isolated environment where I can safely run attacks against machines I own
- Practice offensive techniques from an attacker's perspective using Kali Linux
- Collect and analyze logs to see what attacks look like from the defender's side
- Document everything clearly enough that someone else could rebuild the lab

## Lab Architecture

| Machine | Role | OS | Resources |
|---|---|---|---|
| Host | Runs the lab | Windows | [YOUR CPU / RAM] |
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

- Virtualization and VM resource planning
- Verifying software integrity with SHA256 checksums
- Deploying and configuring attacker and target machines
- Technical documentation

## Chapters

| # | Chapter | Description |
|---|---|---|
| 1 | [Homelab Setup](docs/01-homelab-setup.md) | Installing VirtualBox, verifying the download, and building the Windows 10 and Kali Linux VMs |

More chapters will be added as the lab grows.

## Status

🚧 In progress. This repo is updated as I build.

## Disclaimer

Everything here is done in an isolated lab on machines I own. Don't use these techniques against systems you don't have permission to test.
