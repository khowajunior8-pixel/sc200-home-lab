# SC-200 Home Lab — Project 1: Defender / XDR Attack & Detect Lab

**Goal:** Build a hands-on, zero-cost home lab for **SC-200 (Microsoft Security Operations Analyst)** practice focusing on local endpoint detection, Windows event telemetry, and Microsoft 365 E3 / Entra ID security operations.

---

## 1. Lab Architecture

| Component | Configuration |
| :--- | :--- |
| **Hypervisor** | Oracle VirtualBox |
| **Endpoint VM** | Windows 11 clean install (`SC200-Win-Lab`) |
| **Cloud Tenant** | Standalone Microsoft 365 E3 Trial (`1/25` seats active) |
| **Admin Account** | `<admin>@<tenant>.onmicrosoft.com` (Global Admin) |
| **Licensing Note** | Defender for Endpoint P2 add-on trial was unavailable (paid-only SKU on this tenant). Project 1 uses built-in Windows Defender Antivirus, local Event Viewer telemetry, and E3/Entra ID logs. |

---

## 2. Phase 1: Environment Setup & Billing Protection

1. **Provisioned Windows 11 VM:** Installed a clean Windows 11 image inside Oracle VirtualBox.
2. **Created Standalone M365 E3 Trial:** Bypassed school/managed tenant restrictions by provisioning an independent trial tenant (`$0.00` due today).
3. **Scheduled Auto-Cancellation:** Immediately disabled recurring billing / scheduled trial cancellation in **Microsoft 365 Admin Center → Billing → Your products** to prevent post-trial charges while keeping full access during the trial window.
4. **Verified Portals:** Confirmed active access to `admin.cloud.microsoft` and `security.microsoft.com` under the lab tenant context.

---

## 3. Phase 2: VM Baseline Verification

Before running any detection tests, established and documented the local Microsoft Defender baseline in an **Administrator PowerShell** session inside the VM:

```powershell
Get-MpComputerStatus | Select AMRunningMode, RealTimeProtectionEnabled, TamperProtectionEnabled
![Defender Baseline](./screenshots/Screenshot%202026-12-27%20131023.png)
![EICAR Event Viewer Detection](./screenshots/Screenshot%202026-12-27%20131046.png)
