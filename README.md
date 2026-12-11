<h1 align="center">Take Ownership feature on Windows</h1>

<div align="center">

![Language: PowerShell](https://img.shields.io/badge/Language-PowerShell-5391FE?style=flat-square) ![Target: Windows](https://img.shields.io/badge/Target-Windows-0078D6?style=flat-square) ![Project: Windows Utility](https://img.shields.io/badge/Project-Windows%20Utility-5B6CFF?style=flat-square)

*A PowerShell utility for managing a Take Ownership entry in the Windows Explorer context menu.*

**Developed by [Murat Mehmeti — infinite667](https://github.com/infinite667)**

</div>

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Usage](#usage)
- [What it actually does](#what-it-actually-does)
- [Uninstalling](#uninstalling)
- [License](#license)
- [Disclaimer](#disclaimer)
- [Researcher](#researcher)

---

---

> A PowerShell utility for managing a Take Ownership entry in the Windows Explorer context menu.
A PowerShell script that adds or removes a **"Take Ownership"** entry from the Windows Explorer right-click context menu — letting you quickly take administrative ownership of files, folders, and drives without manually running `takeown` / `icacls` from the command line.

## Features

- Adds "Take Ownership" to the context menu for:
  - **Files** (any file type)
  - **Folders** (with recursive ownership option)
  - **Drives**
- Automatically excludes sensitive system folders (`C:\Windows`, `C:\Program Files`, `C:\Users`, etc.) from the folder menu entry to prevent accidental misuse.
- Self-elevates via UAC — no need to manually "Run as Administrator."
- Idempotent install — safe to run multiple times without creating duplicate entries.
- One script handles both **install** and **uninstall**.

## Requirements

- Windows 10 or Windows 11
- PowerShell 5.0+
- Administrator rights (the script will prompt for elevation automatically)

## Usage

Clone or download the repo, then from PowerShell:

```powershell
# Add "Take Ownership" to the context menu
.\Manage-TakeOwnershipMenu.ps1 -Install

# Remove "Take Ownership" from the context menu
.\Manage-TakeOwnershipMenu.ps1 -Remove
```

Running the script with no parameters defaults to `-Install`.

You can also just right-click the `.ps1` file and choose **Run with PowerShell**.

> **Note:** If the new entry doesn't appear immediately in File Explorer, restart Explorer (`Stop-Process -Name explorer -Force`) or sign out and back in.

## What it actually does

Once installed, right-clicking a file, folder, or drive and selecting **Take Ownership** runs:

```
takeown /f "<path>" [/r /d y]
icacls "<path>" /grant *S-1-3-4:F /t /c /l
```

- `takeown` — transfers ownership of the object to the current user.
- `icacls ... /grant *S-1-3-4:F` — grants Full Control to the currently logged-in interactive user (`S-1-3-4` is the well-known SID for the current user, not a hardcoded account).
- For folders, you'll be prompted whether to apply the change recursively to subfolders/files.

## Uninstalling

Run the script with `-Remove` to cleanly delete all registry keys it created. No other system settings are touched.

## License

MIT — feel free to use, modify, and share.

## Disclaimer

This script modifies the Windows Registry (`HKEY_CLASSES_ROOT`) and grants elevated file/folder permissions. Use at your own risk. Always understand what a script does before running it with administrator rights — review [`Manage-TakeOwnershipMenu.ps1`](./Manage-TakeOwnershipMenu.ps1) before use.

## Researcher

<div align="center">

### Murat Mehmeti

**Cybersecurity Research | Penetration Testing | IT & Security**

[![GitHub](https://img.shields.io/badge/GITHUB-INFINITE667-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=555555)](https://github.com/infinite667)

</div>
