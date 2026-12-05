# ScreenConnect Client (ConnectWise Control) — Low-Latency Remote Support & Unattended Access Agent



**ScreenConnect Client** (also known as **ConnectWise Control Client**) is a high-speed, low-latency **remote desktop support and unattended endpoint access agent** for Windows. Built for Managed Service Providers (`MSPs`), enterprise IT helpdesks, and system administrators, it delivers instant screen sharing, non-intrusive **Backstage** command-line troubleshooting, remote file transfers, and UAC-aware privilege elevation—without requiring inbound firewall ports or VPN tunnels.

[Architecture](#session--relay-architecture) • [Core Capabilities](#core-capabilities--features) • [Silent Deployment](#silent-enterprise-deployment-msi--intune) • [Service & Paths](#windows-service--file-paths) • [Troubleshooting & FAQ](#troubleshooting--faq)

---

### Session & Relay Architecture

ScreenConnect operates over outbound-only encrypted TCP connections through a central relay broker, eliminating NAT/firewall reconfiguration on client networks:

```text
[ Technician Console ]                                [ Managed Windows Endpoint ]
  Host Client / Web Portal                              ScreenConnect.ClientService.exe
       │                                                         │
       ├── 1. Outbound TLS / AES-256 Handshake ─────────────────►│ Relay Server (TCP 443 / 8041)
       ├── 2. Screen Capture & Input Stream (Low-Latency) ◄─────►│ Multi-Monitor Desktop & Audio
       ├── 3. Backstage Hidden Admin Session (System Context) ──►│ CMD / PowerShell (Zero User Disruption)
       ├── 4. UAC Elevation & Safe Mode Reboot Reconnect ───────►│ Persistent Service Hook
       └── 5. Drag-and-Drop File Transfer & Clipboard Sync ─────►│ Encrypted Virtual Channel
```

---

### Core Capabilities & Features

* **Dual Session Modes (Ad-Hoc Support & Unattended Access):**
  * **On-Demand Support (`EXE`):** Lightweight, single-use executable for instant customer screen sharing with automatic cleanup upon session disconnect.
  * **Persistent Access (`MSI`):** Installs as a native background Windows Service (`ScreenConnect Client`) for 24/7 unattended server and workstation management.
* **Non-Intrusive Backstage Mode:** Open an elevated `CMD` or `PowerShell` session behind the scenes in the `SYSTEM` context to run diagnostics, repair services, or deploy patches **without interrupting the active user's desktop**.
* **UAC-Aware Elevation & Safe Mode Reboot:** Seamlessly interact with Windows User Account Control (`UAC`) prompts, switch user accounts, and reboot remote machines directly into **Windows Safe Mode with Networking** with automatic session reconnection.
* **Multi-Monitor & High-DPI Scaling:** Switch between individual remote displays, view all monitors simultaneously, blank the remote guest screen for privacy (`Blank Guest Monitor`), and lock remote keyboard/mouse input during maintenance.
* **End-to-End AES-256 Encryption:** All video frames, keystrokes, clipboard data, and file transfers are secured with **AES-256** block encryption and **HMAC-SHA256** authentication.

---

### Silent Enterprise Deployment (MSI / Intune / RMM)

Deploy pre-configured ScreenConnect unattended access installers silently across endpoints using **Microsoft Intune**, **SCCM/MECM**, **Group Policy (GPO)**, or RMM scripts:

```cmd
:: 1. Silent unattended MSI installation with verbose logging (no UI, no forced reboot)
msiexec.exe /i "ScreenConnect.ClientSetup.msi" /qn /norestart /L*v "%ProgramData%\ScreenConnectInstall.log"

:: 2. Repair an existing ScreenConnect Client service installation
msiexec.exe /fa "ScreenConnect.ClientSetup.msi" /qn /norestart

:: 3. Silent uninstallation by product code or MSI package
msiexec.exe /x "ScreenConnect.ClientSetup.msi" /qn /norestart
```

---

### Windows Service & File Paths

| Component / Registry Hive | Location / Purpose |
| :--- | :--- |
| **Service Binary** | `%ProgramFiles(x86)%\ScreenConnect Client (<InstanceID>)\ScreenConnect.ClientService.exe` |
| **Interactive Client UI** | `%ProgramFiles(x86)%\ScreenConnect Client (<InstanceID>)\ScreenConnect.WindowsClient.exe` |
| **Windows Service Name** | `ScreenConnect Client (<InstanceID>)` — Configured for `Automatic (Delayed Start)` recovery |
| **Configuration Registry** | `HKLM\SYSTEM\CurrentControlSet\Services\ScreenConnect Client (<InstanceID>)\ImagePath` |

---

### Troubleshooting & FAQ

**How do I restart a frozen ScreenConnect unattended agent remotely or via RMM script?**
Restart the ScreenConnect Client service using PowerShell (wildcards handle the unique 16-character instance ID automatically):
```powershell
Get-Service -Name "ScreenConnect Client*" | Restart-Service -Force
```

**Why does the remote screen appear black when connecting to a headless Windows Server or closed laptop?**
Windows suspends desktop composition when no physical monitor is attached. Use **Backstage Mode** to run administrative commands or install a virtual display driver (`IddSampleDriver`) on headless servers.

**What firewall rules are required on restricted corporate endpoints?**
ScreenConnect requires **outbound TCP access** on port **`443`** (HTTPS/WebSocket) and/or port **`8041`** (Relay) to your ScreenConnect server FQDN—no inbound firewall ports are needed.

---

> **Search Keywords & Related Topics:** `ScreenConnect Client` • `ConnectWise Control Client` • `ScreenConnect.ClientSetup.msi` • `Unattended Remote Access Windows` • `MSP Remote Support Tool` • `ScreenConnect Backstage Mode` • `Silent Install ScreenConnect MSI` • `Safe Mode Remote Support` • `AES-256 Remote Desktop` • `Windows RMM Agent` • `Intune MSI Deployment`
