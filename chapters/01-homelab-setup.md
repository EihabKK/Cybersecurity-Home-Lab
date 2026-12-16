# Chapter 1: Homelab Setup

[← Back to README](../README.md)

This chapter covers everything I needed to get the lab running: the hypervisor, a Windows 10 target machine, and a Kali Linux attacker machine.

## What You Need

| Requirement | What I used |
|---|---|
| Host computer | Windows PC with virtualization enabled |
| Hypervisor | Oracle VirtualBox 7.2.24 |
| Target OS | Windows 10 22H2 |
| Attacker OS | Kali Linux 2026.3 (pre-built VirtualBox image) |
| Free disk space | Roughly 130 GB across both VMs (50 GB + 80 GB) |
| Memory | At least 8 GB host RAM to comfortably run both VMs (4 GB + 2 GB allocated) |

---

## 1. Installing VirtualBox

### Objective
I needed a hypervisor to run my virtual machines. I chose Oracle VirtualBox and verified the installer's integrity before running it, so I know the file wasn't corrupted or tampered with.

### Steps

**Downloading the installer**

I downloaded the Windows installer for version 7.2.24 (`VirtualBox-7.2.24-175303-Win.exe`) from the official VirtualBox site rather than a third-party mirror.

<img width="2516" height="1249" alt="1797331025565_image" src="https://github.com/user-attachments/assets/f596c955-f2ee-44a7-a70f-eab94b822207" />


**Locating the official checksums**

Oracle publishes SHA256 and MD5 checksums for every release file. I used the SHA256 list since MD5 is no longer considered reliable for integrity checks.

<img width="2534" height="1078" alt="1797331051616_image" src="https://github.com/user-attachments/assets/521f42cd-369e-42af-bcf0-2d258efc3ac0" />

<img width="2513" height="1359" alt="1797331067487_image" src="https://github.com/user-attachments/assets/40bfa6a6-a4c6-4119-8f70-2fff67d88849" />

**Hashing my downloaded file**

In PowerShell, I generated the SHA256 hash of the installer:

```powershell
Get-FileHash .\VirtualBox-7.2.24-175303-Win.exe
```

<img width="1331" height="476" alt="1797331095094_image" src="https://github.com/user-attachments/assets/776e11cd-b468-4605-81b2-c266857ad26c" />

**Comparing the hashes**

I searched the checksum page for the tail end of my hash. It returned exactly one match, on the line for the Windows installer.

<img width="2516" height="773" alt="1797331139724_image" src="https://github.com/user-attachments/assets/92f6840e-a334-463d-9ea2-ca6dbce511ba" />

### Results

| Source | SHA256 |
|---|---|
| Oracle published checksum | `689ce8e01977ebbc083ff2b7ba330f827d96e4a2d571738ef7882edf2a454bb5` |
| My downloaded file | `689CE8E01977EBBC083FF2B7BA330F827D96E4A2D571738EF7882EDF2A454BB5` |

The hashes match (PowerShell prints uppercase, Oracle lists lowercase, but the values are identical), so the installer was safe to run.

---

## 2. Building the Windows 10 Target VM

### Objective
With VirtualBox installed, the next step was creating the machine I'll be attacking. I chose Windows 10 because it's the most common desktop OS in real environments.

### Steps

**Getting Windows 10**

I downloaded Windows 10 22H2 from Microsoft's official download page.

<img width="1512" height="810" alt="image" src="https://github.com/user-attachments/assets/3fbdd01c-2500-4992-a1cc-8bc9630690ce" />

**Creating the VM**

I created a new VM named **HomeLab** in VirtualBox with these settings:

| Setting | Value |
|---|---|
| Name | HomeLab |
| OS | Windows 10 (64-bit) |
| Memory | 4096 MB |
| Disk | 50 GB (HomeLab.vdi) |
| Graphics | VBoxSVGA, 128 MB video memory |
| Network | Adapter 1: Intel PRO/1000 MT Desktop (NAT) |

<img width="1092" height="1110" alt="image" src="https://github.com/user-attachments/assets/29c3ef09-c1e3-4dbf-b62e-fe90f00c7073" />

**Booting the VM**

After the installation finished, I started the VM and Windows 10 booted to the desktop.

<img width="1001" height="857" alt="image" src="https://github.com/user-attachments/assets/90d952f8-0350-43bf-9d72-7e66f91dfe82" />

### Results
The HomeLab VM boots into a working Windows 10 desktop and is ready to be used as a target machine.

---

## 3. Building the Kali Linux Attacker VM

### Objective
I needed an attacker machine, so I set up Kali Linux, a Debian-based distribution that ships with a large set of penetration testing tools.

### Steps

**Downloading the pre-built image**

Instead of installing Kali from an ISO, I used the pre-built VirtualBox image from the Kali website. It comes already installed and configured, which saves time and avoids the installer.

<img width="1482" height="812" alt="image" src="https://github.com/user-attachments/assets/646b25c2-3e35-4736-859d-3a14b96337d5" />

**Importing into VirtualBox**

I added the image to VirtualBox and checked the resources:

| Setting | Value |
|---|---|
| Name | kali-linux-2026.3-virtualbox-amd64 |
| OS | Debian (64-bit) |
| Memory | 2048 MB |
| Processors | 2 |
| Disk | 80.09 GB (.vdi) |
| Graphics | VMSVGA, 128 MB video memory |
| Network | Adapter 1: Intel PRO/1000 MT Desktop (NAT) |

<img width="1092" height="1095" alt="image" src="https://github.com/user-attachments/assets/d10b3086-e018-40a6-938b-6e659939e015" />

**Booting the VM**

I started the VM and Kali booted to its desktop.

<img width="1261" height="934" alt="image" src="https://github.com/user-attachments/assets/5f60d0f8-2419-4317-be83-49774c7dbe17" />

### Results
Both machines are now built. VirtualBox Manager shows HomeLab (Windows 10) and the Kali VM side by side, and both boot successfully.

### Notes
- Both VMs are on the default **NAT** adapter, which gives them internet access but keeps them from reaching each other. I'll change this in the networking chapter so Kali can reach the Windows machine.
- Windows 10 reached end of support in October 2025, so it no longer gets security updates. That makes it a realistic target, but it also means the VM should stay isolated from my real network.
- The pre-built Kali image ships with default credentials. I'll change them before exposing the VM to any network.

---

[Next chapter →](#)
