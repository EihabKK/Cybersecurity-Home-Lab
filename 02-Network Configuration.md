# Chapter 2: Network Configuration

[← Previous: Homelab Setup](01-homelab-setup.md) | [Back to README](https://github.com/EihabKK/Cybersecurity-Home-Lab/blob/main/README.md)

Both of my VMs started on the default NAT adapter. That works for general use, but it keeps the machines from talking to each other and isn't safe for malware testing. In this chapter I compare VirtualBox's network modes, pick the right one for my lab, and connect Kali and Windows 10 on an isolated network.

## Choosing a Network Mode

VirtualBox offers several ways to attach a VM to a network. These are the ones that matter for this lab:

| Mode | Internet access | VMs reach each other | Host reaches VMs | Isolation |
|---|---|---|---|---|
| **NAT** | Yes | No | No | Medium |
| **NAT Network** | Yes | Yes | No | Medium |
| **Bridged Adapter** | Yes | Yes | Yes | None (VM sits on my real network) |
| **Host-only Adapter** | No | Yes | Yes | High |
| **Internal Network** | No | Yes (same network name only) | No | Highest |

In plain terms:

- **NAT:** The VM shares my computer's internet connection and is hidden behind it. Easy and safe for browsing and downloads, but each VM is on its own and can't talk to the others.
- **NAT Network:** Like NAT, but VMs on the same NAT network can reach each other and the internet.
- **Bridged Adapter:** The VM becomes a real device on my home network, as if I plugged a new computer into my router. Useful when other physical devices need to reach it, but risky for anything dangerous.
- **Host-only Adapter:** VMs can talk to each other and to my host PC, with no internet. The host is part of that network, so it's less isolated than it looks.
- **Internal Network:** VMs can only talk to other VMs with the same network name. No internet, and not even my host can reach them.

## Two Scenarios

**Scenario 1: Testing tools.** If I only want to try tools, download packages, or browse, the default **NAT** is fine. There's nothing dangerous in the lab, and the VM keeps internet access for updates.

**Scenario 2: Testing malware or running attacks.** Here I want the machines completely cut off from the internet and from my real network, so nothing can leak out or spread. **Internal Network** is the best fit: the VMs can only see each other, and my host and home network can't be reached.

**This lab uses Scenario 2.** Kali and Windows 10 go on an Internal Network so I can attack and observe safely.

## Network Plan

| Machine | Role | Adapter | Network name | IP address | Subnet mask |
|---|---|---|---|---|---|
| HomeLab | Target (Windows 10) | Internal Network | `labtest` | 192.168.20.10 | 255.255.255.0 (/24) |
| Kali Linux | Attacker | Internal Network | `labtest` | 192.168.20.11 | 255.255.255.0 (/24) |

There's no default gateway or DNS server on purpose. Without a route out, nothing in the lab can reach the internet.

---

## Configuration

### Step 1: Switching both VMs to an Internal Network

With the VM powered off, I opened **Settings → Network → Adapter 1**. The **Attached to** dropdown lists every mode from the table above.

<img width="1349" height="878" alt="image" src="https://github.com/user-attachments/assets/62cf143c-b586-491a-9724-5e084bdb0749" />

I changed it from **NAT** to **Internal Network** and named the network `labtest`. I did this on both VMs. The names must match exactly, because that name is what puts the machines on the same virtual switch.

| Setting | Value |
|---|---|
| Attached to | Internal Network |
| Name | labtest |
| Adapter Type | Intel PRO/1000 MT Desktop (82540EM) |
| Promiscuous Mode | Deny |

<img width="1363" height="883" alt="image" src="https://github.com/user-attachments/assets/b983fa28-8640-410a-89e9-8377be3d23ae" />

<img width="1347" height="878" alt="image" src="https://github.com/user-attachments/assets/a547381c-44ef-478c-b848-78d3a02df8d0" />

### Step 2: Setting a static IP on Windows 10

An Internal Network has no DHCP server, so nothing hands out addresses automatically. I assigned static IPs myself.

On Windows I went to **Settings → Network & Internet → Change adapter options**.

<img width="1013" height="756" alt="image" src="https://github.com/user-attachments/assets/6c04683b-4554-4d5b-9272-88363f2a81f9" />

Then I right-clicked **Ethernet → Properties → Internet Protocol Version 4 (TCP/IPv4) → Properties**. It was set to obtain an address automatically.

<img width="1006" height="745" alt="image" src="https://github.com/user-attachments/assets/a8f0e54c-76dd-49ad-a47c-2ca391fb3e05" />

I switched to **Use the following IP address** and entered:

| Field | Value |
|---|---|
| IP address | 192.168.20.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway | (blank) |
| DNS servers | (blank) |

<img width="1013" height="754" alt="image" src="https://github.com/user-attachments/assets/956a3641-7866-4d8b-955a-c3a30fbddabb" />

### Step 3: Setting a static IP on Kali

On Kali I opened **Network Connections → Wired connection 1 → IPv4 Settings**, changed the method from Automatic to **Manual**, and added:

| Field | Value |
|---|---|
| Address | 192.168.20.11 |
| Netmask | 24 |
| Gateway | (blank) |

<img width="1270" height="836" alt="image" src="https://github.com/user-attachments/assets/a64b1fac-2204-4b69-bad2-7629b7532d7c" />

---

## Verification

**Checking Kali's address.** I ran `ifconfig` in the terminal. `eth0` shows `192.168.20.11` with netmask `255.255.255.0`.

```bash
ifconfig
```

<img width="1263" height="824" alt="image" src="https://github.com/user-attachments/assets/c1277c74-6c7e-41d7-a09e-b875dcd3e94b" />

**Testing connectivity.** From the Windows VM I confirmed the address with `ipconfig`, then pinged Kali:

```cmd
ipconfig
ping 192.168.20.11
```

<img width="1020" height="731" alt="image" src="https://github.com/user-attachments/assets/e5b7ddb8-4a94-4dbf-9050-865a4de6e04b" />

## Results

| Check | Result |
|---|---|
| Windows IP | 192.168.20.10/24 |
| Kali IP | 192.168.20.11/24 |
| Windows → Kali ping | Replies received (2–4 ms) |
| Default gateway | None, so no route to the internet or my real network |

The two VMs now communicate on their own private network, and neither can reach the internet or my host machine. That's the isolation I need for attack and malware testing.

## Notes

- **Static IPs are required.** An Internal Network has no DHCP, so each VM needs an address set by hand. Both must be in the same subnet (`192.168.20.0/24`).
- **The isolation has a cost.** With no internet, I can't update or install packages on these VMs. If I need that, I'll temporarily switch the adapter back to NAT, then return it to `labtest` before running anything risky.

---

[Next chapter →](https://github.com/EihabKK/Cybersecurity-Home-Lab/blob/main/03-Simulating%20an%20Attack.md)
