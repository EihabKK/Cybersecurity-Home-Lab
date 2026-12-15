# Cybersecurity-Home-Lab
Documenting my journey building a cybersecurity home lab step-by-step from scratch.

## Downloading and Verifying VirtualBox

### Objective
Before building the lab, I needed a hypervisor to run my virtual machines. I chose Oracle VirtualBox and wanted to verify the installer's integrity before running it, so I know the file wasn't corrupted or tampered with during download.

### Steps

**1. Downloading VirtualBox**

I went to the official VirtualBox download page and grabbed the Windows installer for version 7.2.24 (`VirtualBox-7.2.24-175303-Win.exe`). I downloaded it from the official source rather than a third-party mirror to reduce the risk of a modified installer.

![VirtualBox download page](screenshots/01-virtualbox-download-page.png)

**2. Locating the official checksums**

Further down the page, Oracle publishes SHA256 and MD5 checksums for every release file. I opened the **SHA256 checksums** link, since SHA256 is the stronger algorithm. MD5 is considered broken for integrity guarantees.

![VirtualBox file checksums section](screenshots/02-virtualbox-checksums-section.png)

The page lists the expected hash for every package. The one I need is next to `VirtualBox-7.2.24-175303-Win.exe`.

![Published SHA256 checksum list](screenshots/03-virtualbox-sha256-list.png)

**3. Hashing my downloaded file**

In PowerShell, I navigated to my Downloads folder and generated the SHA256 hash of the installer with `Get-FileHash`:

```powershell
Get-FileHash .\VirtualBox-7.2.24-175303-Win.exe
```

![Get-FileHash output in PowerShell](screenshots/04-powershell-get-filehash.png)

**4. Comparing the hashes**

I copied the tail end of my computed hash into the browser's find tool on the checksum page. It returned exactly one match (1/1), highlighting the line for the Windows installer.

![Hash match highlighted in the checksum list](screenshots/05-hash-match-verified.png)

### Results

| Source | SHA256 |
|---|---|
| Oracle published checksum | `689ce8e01977ebbc083ff2b7ba330f827d96e4a2d571738ef7882edf2a454bb5` |
| My downloaded file | `689CE8E01977EBBC083FF2B7BA330F827D96E4A2D571738EF7882EDF2A454BB5` |

The hashes match (PowerShell outputs uppercase, Oracle lists lowercase, but the values are identical). The installer is intact and unmodified, so it was safe to install.

### Key Takeaways
- Verifying file hashes is a basic but important habit for supply chain security, especially for software that will run with elevated privileges.
- A checksum from the same website as the download protects against corruption and a tampered mirror or download path. It does not protect against a compromised vendor site. Where available, a GPG signature adds stronger assurance.
- Searching for a partial hash is a quick check, but comparing the full string (or using PowerShell's `-eq` operator) is more rigorous.
