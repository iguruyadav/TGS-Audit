# 🛡️ TGS Master Audit Tool v9.6.1

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?style=for-the-badge&logo=powershell)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows)
![License](https://img.shields.io/badge/License-Private-red?style=for-the-badge)

**The ultimate asset tracking and security enforcement solution.** Automated. Cloud-Synced. Secure.

---

## 🔥 Quick Start (Admin Mode)
Download the script, Right-click **PowerShell (Admin)** and paste this:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; .\AuditTool_v9.6.1.ps1


***

### 2. 📘 `USER_GUIDE.md`
*Copy this code for your comprehensive user manual.*

```markdown
# 🚀 TGS Audit Tool - User Guide

![Version](https://img.shields.io/badge/Version-v9.6.1-blue?style=flat-square) ![Guide](https://img.shields.io/badge/Type-Official%20Manual-orange?style=flat-square)

Welcome to the official guide for the **TGS Master Audit Tool**. This utility helps IT staff catalog hardware and enforce security policies with a simple GUI.

---

## 📑 Table of Contents
1. [Hardware Audit Mode](#-1-hardware-audit-mode)
2. [Security Check Mode](#-2-security-check-mode)
3. [Troubleshooting](#-3-troubleshooting)

---

## 🖥️ 1. Hardware Audit Mode
*The default screen for cataloging physical assets.*

### ✅ Automated Fields (Read-Only)
The tool auto-detects these values to prevent human error:
* **Network:** IP Address & MAC Address (uses new v9.6.1 backup detection).
* **Internals:** CPU Model, Motherboard, RAM Slots, Storage Type.

### ✍️ Manual Entry (Required)
You must fill these in before uploading:
1. **Asset Tag:** The "TT-Code" sticker on the case.
2. **Displays:** Brand, Size, and Unique Code (`TGS-D-xxx`) for up to 2 monitors.
3. **Peripherals:** Select Brand/Model for Mouse, Keyboard, and Headset.

### ☁️ Uploading
Click the **Green Button** at the bottom:
* **"UPLOAD ALL DATA"**: Syncs hardware + security status to the Google Sheet.
* *Note: If the button turns Red, check your internet connection.*

---

## 🛡️ 2. Security Check Mode
*Click the "SECURITY CHECK" button in the top right.*

### 🔌 USB Storage Control
Manage access to Flash Drives/External HDDs.
- **🔴 BLOCK USB:** Disables storage drivers (Keyboards/Mice still work).
- **🟢 ALLOW USB:** Restores normal access.

### 📋 RDP Clipboard Security
Prevent data theft via Remote Desktop.
- **🔴 BLOCK:** Users cannot copy/paste text or files out of the PC.
- **🟢 ALLOW:** Clipboard sharing is enabled.

### 🌍 Browser Domain Whitelist
Restrict internet access to specific email domains only.
1. Enter domain (e.g., `*@outlook.com`).
2. Click **ADD**.
3. Click **APPLY FIX** (⚠️ This closes all open browsers).

### ⏰ Silent Schedule
- **ENABLE:** Sets a Windows Task to run quietly every Mon/Fri at 12:00 PM.
- **TEST SILENT RUN:** Runs the background script immediately to verify data upload.

---

## 🔧 3. Troubleshooting

| Problem | Solution |
| :--- | :--- |
| **Script won't open** | Right-click the file and select **"Run as Administrator"**. |
| **IP Address is Empty** | Connect to the internet. If on Wi-Fi, ensure it's the primary adapter. |
| **Upload Fails (Red Button)** | Verify the `$GoogleAPI` URL inside the script is correct. |
| **"Script is disabled" error** | Open PowerShell as Admin and run: `Set-ExecutionPolicy RemoteSigned`. |

---
*Created by Yadav Guru Prasad*
