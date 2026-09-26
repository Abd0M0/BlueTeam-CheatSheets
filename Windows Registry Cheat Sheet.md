# 🪟 Windows Registry Cheat Sheet for DFIR

A consolidated registry reference merged from the 13Cubed Registry Cheat Sheet, a Windows Forensics artifact guide, the MalwareArchaeology Registry Auditing Cheat Sheet, and a Windows Registry Attacks reference.

Written in standard Markdown table syntax so it renders correctly everywhere — GitHub, VS Code, Obsidian, Typora, etc. Each category below uses an emoji tag in place of a background color, since GitHub strips inline CSS.

## 🎨 Category Legend

| Tag | Category | Meaning |
|---|---|---|
| 🟢 | **Evidence of Execution** | Proves a program actually ran |
| 🔴 | **Persistence / Autoruns** | Attacker mechanisms to survive reboot |
| 🟣 | **User Activity / File Access** | What the user opened, browsed, searched |
| 🔵 | **USB / External Device Forensics** | Removable media history |
| 🟠 | **Network Forensics** | Networks connected to, config, RDP |
| ⚫ | **Anti-Forensics / Attacker Techniques** | Known malicious registry abuse patterns |
| ⚪ | **System & Account Info** | Baseline system/user configuration |
| 🔷 | **Auditing Recommendations** | What to configure to *generate* these logs |

---

## 🧱 Registry Hives Overview

| Hive | Function |
|---|---|
| **HKEY_CLASSES_ROOT (HKCR)** | Registered applications, file associations, OLE Class IDs. Merges `HKLM\Software\Classes` and `HKCU\Software\Classes`, with user settings taking priority. |
| **HKEY_CURRENT_USER (HKCU)** | Settings for the currently logged-on user only (desktop, personalization, per-user autoruns). Dynamically linked to a subkey under HKU. |
| **HKEY_LOCAL_MACHINE (HKLM)** | System-wide settings applying to all users: hardware, installed software, services, security settings. |
| **HKEY_USERS (HKU)** | Master list of every user profile's settings. `HKU\<SID>` = that user's HKCU. |
| **HKEY_CURRENT_CONFIG (HKCC)** | Currently active hardware profile. |

**Registry hive files on disk:**
- `C:\Windows\System32\Config\SYSTEM`, `SOFTWARE`, `SAM`, `SECURITY`
- `C:\Users\<username>\NTUSER.DAT` (HKCU)
- `C:\Users\<username>\AppData\Local\Microsoft\Windows\UsrClass.dat` (HKCU\Software\Classes)

---

## 🟢 Evidence of Execution

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **UserAssist** | Per-user evidence of execution for GUI programs: run count, focus count/time, last executed timestamp (ROT13-encoded). | `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist` | Registry Explorer |
| **ShimCache (AppCompatCache)** | Evidence of execution (in Win10+, execution likely if last 4 bytes = `00 00 00 01`). Stores full path + last-modified (M) timestamp. Cleared on reboot from memory but persisted in the registry. | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache\AppCompatCache` — stored in `C:\Windows\System32\Config\SYSTEM` | AppCompatCacheParser |
| **Amcache** | Executable/script file name and full path, whether the file actually ran, Standard Information last-modified date, binary file size. | File: `C:\Windows\AppCompat\Programs\Amcache.hve` | AmcacheParser |
| **MUICache** | Per-user evidence of execution for GUI programs. Execution time is **NOT** tracked here (unlike UserAssist). Low noise, good for auditing. | `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache`<br>`HKCU\Software\Microsoft\Windows\ShellNoRoam\MUICache` | Registry Explorer, RegRipper |
| **RunMRU** | History of commands typed into Start → Run. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU` | Registry Explorer |
| **Prefetch settings key** | Confirms whether Prefetch (0=disabled, 1=app only, 2=boot only, 3=both) is enabled — explains an empty `C:\Windows\Prefetch` directory. | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters` | PECmd (for the actual .pf files at `C:\Windows\Prefetch`) |

---

## 🔴 Persistence / Autoruns

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **Run / RunOnce keys** | #1 most common persistence location. Executes a program at user logon. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` (current user)<br>`HKCU\...\RunOnce`<br>`HKLM\Software\Microsoft\Windows\CurrentVersion\Run` (all users)<br>`HKLM\...\RunOnce` | Autoruns (Sysinternals), Registry Explorer |
| **Services (ImagePath)** | Attackers redirect a legitimate service's binary path to a malicious executable, or install a new malicious service. `Start` value: 0=Boot, 1=System, 2=Automatic, 3=Manual, 4=Disabled. | `HKLM\SYSTEM\CurrentControlSet\Services\<name>\ImagePath`<br>`HKLM\SYSTEM\CurrentControlSet\Services\<name>\Start` | Registry Explorer, Autoruns |
| **Winlogon Userinit / Shell** | Hijacks the user logon process to execute a malicious script alongside (or instead of) `userinit.exe`/`explorer.exe`. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon` (Userinit, Shell values) | Registry Explorer |
| **AppInit_DLLs** | Any DLL listed here is auto-loaded into every process that links `user32.dll` — used for DLL injection into all launched applications. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Windows\AppInit_DLLs` | Autoruns, Registry Explorer |
| **BootExecute** | Rootkit technique — adds itself for execution before the OS fully loads, ahead of most security tooling. | `HKLM\System\CurrentControlSet\Control\Session Manager\BootExecute` | Registry Explorer |
| **Image File Execution Options (IFEO) "Debugger"** | Classic technique to hijack execution of a legit .exe (e.g., `sethc.exe` / `utilman.exe` for RDP backdoors) by pointing its "Debugger" value at another binary (e.g., `cmd.exe`). | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\<binary>\Debugger` | Registry Explorer |
| **Scheduled Tasks (Task Scheduler)** | Persistence via scheduled execution — complements Event IDs 4698/106/141 in logs. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache` | Autoruns, Registry Explorer |
| **Office Add-ins (Outlook / Word / PowerPoint / Excel)** | Malicious Office add-in loaded automatically when the Office app starts. | `HKCU\Software\Microsoft\Office\Outlook\Addins`<br>`HKCU\Software\Microsoft\Office\Word\Addins`<br>`HKCU\Software\Microsoft\Office\PowerPoint\Addins`<br>(also under `HKLM\...` and `HKLM\Software\Wow6432Node\...`) | Registry Explorer |
| **Shell Extensions / Browser Helper Objects (BHOs)** | Malicious shell extension or IE/Explorer BHO loaded automatically. | `HKLM\Software\Microsoft\Windows\CurrentVersion\Explorer\Browser Helper Objects`<br>`HKLM\...\Explorer\ShellExecuteHooks`<br>`HKLM\...\Explorer\ShellIconOverlayIdentifiers` | Registry Explorer, Autoruns |
| **Startup folder pointer (User Shell Folders)** | Redirects the Startup folder location to attacker-controlled path, or adds a malicious shortcut into it. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` | Registry Explorer |
| **App Paths** | Can be abused to hijack what executable runs when a known app name is invoked. | `HKCU\Software\Microsoft\Windows\CurrentVersion\App Paths`<br>`HKLM\Software\Microsoft\Windows\CurrentVersion\App Paths` | Registry Explorer |
| **PATH environment variable hijack** | Prepends a malicious directory to PATH so legitimate command names resolve to attacker binaries first. | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment\Path` | Registry Explorer |
| **SharedDLLs hijack** | Replaces a legitimate shared DLL reference with a malicious one (DLL hijacking). | `HKLM\Software\Microsoft\Windows\CurrentVersion\SharedDLLs` | Registry Explorer |
| **AppCertDlls** | DLLs listed here load into every process calling `CreateProcess` — used for injection/persistence; key does not exist by default (its presence alone is suspicious). | `HKLM\System\CurrentControlSet\Control\Session Manager\AppCertDlls` | Registry Explorer |

---

## 🟣 User Activity / File & Folder Access

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **RecentDocs** | Recently opened files/folders, per user. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs` | Registry Explorer |
| **OpenSavePidlMRU / LastVisitedPidlMRU (ComDlg32)** | Tracks files accessed via Open/Save dialogs and the apps used to open/save files. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\ComDlg32\OpenSavePidlMRU`<br>`HKCU\...\ComDlg32\LastVisitedPidlMRU` | Registry Explorer |
| **ShellBags** | Tracks view, icon, position, and size of Explorer folders. **Persists even after the original folder/device is deleted** — strong evidence a folder existed and was browsed. | (NTUSER.dat) `HKCU\Software\Microsoft\Windows\ShellNoRoam\BagMRU`<br>(UsrClass.dat) `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\BagMRU`<br>`...\Shell\Bags` | ShellBags Explorer |
| **TypedPaths** | Paths manually typed into the Explorer address bar. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\TypedPaths` | Registry Explorer |
| **WordWheelQuery** | Explorer search history (Win11 22H2/Server 2022 and earlier). | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery` | Registry Explorer |
| **IE Typed URLs** | URLs manually typed by the user into Internet Explorer. | `NTUSER.DAT\Software\Microsoft\Internet Explorer\TypedURLs` | Registry Explorer |
| **Taskband pinned items** | Apps pinned to the taskbar (complements JumpLists AutomaticDestinations/CustomDestinations at `...\Recent\AutomaticDestinations`). | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Taskband` (Favorites, FavoritesResolve) | Registry Explorer |
| **Remote Desktop MRU (client side)** | RDP servers this machine has connected *to* (outbound RDP client history). | `HKEY_USERS\{SID}\Software\Microsoft\Terminal Server Client\Default\Servers` | Registry Explorer |
| **Last Registry Key Viewed** | Last key browsed to in Regedit — potential evidence the user/attacker was manually digging in the registry. | `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Applets\Regedit\LastKey` | Registry Explorer |
| **Recycle Bin bypass flag** | 1 = files deleted from this volume bypass the Recycle Bin entirely (NukeOnDelete). | `NTUSER.DAT\Software\Microsoft\Windows\CurrentVersion\Explorer\BitBucket\Volume\{GUID}\NukeOnDelete` | Registry Explorer |
| **Libraries** | Monitored media folders (Documents, Pictures, Music, Videos) users use to find their media. | File: `C:\Users\%USERNAME%\AppData\Roaming\Microsoft\Windows\Libraries\Documents.library-ms` | — |

---

## 🔵 USB / External Device Forensics

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **USB / USBSTOR** | USB Vendor ID/Product ID (USB) and Class ID/Serial # (USBSTOR) — identifies exact device connected. | `HKLM\SYSTEM\CurrentControlSet\Enum\USB`<br>`HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR` | Registry Explorer, USBDeviceForensics, RegRipper |
| **USB First Install / Last Connected / Last Removed** | Key `####` value timestamps: **0064**=First Install (Win7/8), **0066**=Last Connected (Win8+), **0067**=Last Removal (Win8+). | `HKLM\SYSTEM\CurrentControlSet\Enum\USBSTOR\<Ven_Prod_Ver>\<Serial#>\Properties\{83da6326-97a6-4088-9453-a1923f573b29}\####` | Registry Explorer |
| **MountedDevices** | Maps device Serial # to Drive Letter and Volume GUID assigned to the USB device. | `HKLM\SYSTEM\MountedDevices` | Registry Explorer |
| **Windows Portable Devices** | Maps device Serial # to the FriendlyName / Volume Name the user saw. | `HKLM\Software\Microsoft\Windows Portable Devices\Devices` | Registry Explorer |
| **EMDMgmt (ReadyBoost)** | Volume Serial Number history (decimal → convert to hex) — complete history even across multiple reformats of the same device. Only present if system drive is NOT an SSD. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\EMDMgmt` | Registry Explorer |
| **Mountpoints2** | Combined with the Volume GUID from MountedDevices, identifies *which user* actually mounted the USB device. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Mountpoints2` | Registry Explorer |
| **setupapi logs (non-registry)** | First-time USB device connection log; search by device Serial #. | XP: `C:\Windows\setupapi.log`<br>Vista+: `C:\Windows\inf\setupapi.dev.log` | Text search |

---

## 🟠 Network Forensics

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **NetworkList Signatures** | Evidence of every network (Wi-Fi/wired) a machine has ever connected to via Network Location Awareness (NLA). Records DefaultGatewayMac, DnsSuffix, SSID (FirstNetwork), ProfileGuid. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\NetworkList\Signatures\Unmanaged` (non-domain)<br>`...\Signatures\Managed` (domain networks) | Registry Explorer |
| **NetworkList Profiles** | Network Type + First/Last Connected times per network, keyed by ProfileGuid. Key last-write time = last time connected. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles\{GUID}` | Registry Explorer |
| **Nla Cache** | Additional cached network connection data. | `HKLM\Software\Microsoft\Windows NT\CurrentVersion\NetworkList\Nla\Cache` | Registry Explorer |
| **Network Interfaces / DHCP config** | Network interface configuration; record the Interface GUID. DHCP-assigned IP address per interface. | `HKLM\SYSTEM\CurrentControlSet\services\Tcpip\Parameters\Interfaces\{GUID}` (DhcpIPAddress value) | Registry Explorer |
| **Network Shares** | All network shares configured on this system. | `HKLM\SYSTEM\CurrentControlSet\services\LanmanServer\Shares` | Registry Explorer |
| **Firewall State** | 0 = off, 1 = on, per profile. | (Private) `...\Services\SharedAccess\Parameters\Firewallpolicy\StandardProfile\EnableFirewall`<br>(Public) `...\PublicProfile\EnableFirewall`<br>(Domain) `...\DomainProfile\EnableFirewall`<br>under `HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters\Firewallpolicy` | Registry Explorer |
| **Remote Desktop (RDP) enabled/disabled** | 1 = RDP OFF, 0 = RDP ON — a value flip here can indicate an attacker enabling RDP for lateral movement/persistence. | `HKLM\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections` | Registry Explorer |

---

## ⚪ System & Account Info

| Artifact | Forensic Value | Location (Registry / Path) | Tools |
|---|---|---|---|
| **Time Zone** | Essential for correlating timestamps across evidence — includes Bias, DaylightBias, StandardBias, ActiveTimeBias, TimeZoneKeyName. | `HKLM\SYSTEM\ControlSet00#\Control\TimeZoneInformation` | Registry Explorer |
| **Windows Product Info** | OS version/build info. | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion` | Registry Explorer |
| **Computer Name** | Hostname at time of imaging. | `HKLM\SYSTEM\ControlSet00#\Control\ComputerName\ComputerName` | Registry Explorer |
| **Legal Notice Text** | Text shown to user at the logon screen (banner) — configuration baseline check. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` | Registry Explorer |
| **NTFS Last Accessed tracking** | Whether NTFS is tracking last-accessed timestamps on this volume — affects reliability of file access time evidence. | `HKLM\SYSTEM\ControlSet00#\Control\FileSystem` | Registry Explorer |
| **Installed Applications** | Software install history, including uninstalled apps that may still leave keys behind. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall`<br>`HKLM\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall` | Registry Explorer |
| **Shutdown Time** | Last shutdown time (little-endian encoded). | `HKLM\SYSTEM\ControlSet001\Control\Windows\ShutdownTime` | Registry Explorer |
| **Last User Logged In** | SAM name of the last interactively logged-on user. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\LastLoggedOnUser` | Registry Explorer |
| **User Sessions (volatile)** | During a *live* session, logged-on users recorded here — volatile, only useful on a live system or memory dump. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI\SessionData\<#>\LastLoggedOnSamUser` | Registry Explorer |
| **Local Users (name, password hint, login date)** | Local account enumeration and metadata. | `SAM\Domains\Users`<br>`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`<br>`SAM\SAM\Domains\Account\Users\<hex>\UserPasswordHint` | Registry Explorer, RegRipper |
| **UAC Enabled** | Whether User Account Control is enabled (limits non-admins from performing admin tasks). | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Policies\System\EnableLUA` | Registry Explorer |

### 🔑 Default Security Identifiers (SIDs) Reference

| SID | Meaning |
|---|---|
| **S-1-0-0** | A group with no members |
| **S-1-1-0** | Group that includes all users (Everyone) |
| **S-1-2-0** | Users who logged on locally |
| **S-1-2-1** | Users on the physical console |
| **S-1-3-0** | The user who created the object (Creator Owner) |
| **S-1-3-1** | Primary group of the user who created the object |
| **S-1-5-2** | Users logging on via network |
| **S-1-5-7** | Anonymous logged-on users |
| **S-1-5-18** | The OS itself (Local System) |
| **S-1-5-20** | Service account (Network Service) |
| **S-1-5-32-544** | Group of all Administrators |
| **S-1-5-21-????-500** | The system's built-in Administrator |

---

## ⚫ Anti-Forensics & Known Attacker Techniques

| Attack | Purpose | Key Modified / Location | Example |
|---|---|---|---|
| **Kovter-style persistence** | Fileless malware writes code directly into the registry to execute on startup. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Kovter modifies this Run key to execute its script on every boot. |
| **Fake update malware install** | Malicious pop-up (e.g., fake Flash update) writes to the registry to trigger further payload execution. | `HKCU\Software\Classes\clsid` | Registry change on click that triggers malware execution. |
| **Service hijacking (ImagePath)** | Privilege escalation by redirecting a legitimate service to a malicious binary. | `HKLM\System\CurrentControlSet\Services\<svcname>\ImagePath` | Attacker repoints a legit service's ImagePath to malware. |
| **RAT persistence** | Remote Access Trojan ensures it survives reboot. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | RAT adds itself to Run to auto-start. |
| **Ransomware activation (Ryuk-style)** | Loads ransomware encryption routine at startup. | `HKLM\Software\Microsoft\Windows\CurrentVersion\Run` | New Run value pointing to the encryptor. |
| **System Restore manipulation** | Anti-forensics — disables System Restore to hide activity or block recovery. | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\SystemRestore` | Malware disables System Restore functionality. |
| **Disabling security tools** | Turns off real-time AV protection. | `HKLM\Software\[Antivirus Name]\RealTime Protection` | Sets protection key to 0. |
| **Logon hijack (Userinit/Shell)** | Executes malicious code at every user logon. | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit` | Userinit modified to include a malicious script. |
| **Early execution (BootExecute)** | Rootkit executes before the OS fully loads, ahead of most defenses. | `HKLM\System\CurrentControlSet\Control\Session Manager\BootExecute` | Rootkit adds itself to BootExecute. |
| **Startup folder pointer abuse** | Adds a malicious shortcut into the Startup folder via registry redirection. | `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` | New entry points to malware executable. |
| **Fileless malware (WMI + CLSID)** | Stores/executes next-stage payload without touching disk. | `HKCU\Software\Classes\clsid` | Payload stored in CLSID key, triggered via WMI event subscription. |
| **DLL hijacking (SharedDLLs)** | Loads a malicious DLL in place of a legitimate one. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\SharedDLLs` | Modified to reference bogus DLL. |
| **PATH hijack (command interception)** | Redirects execution of legitimate commands to malicious executables. | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment\Path` | Malicious directory appended to PATH. |
| **Service hijack via weak permissions** | Exploits misconfigured ACLs on a service key to launch code at service start. | `HKLM\System\CurrentControlSet\Services\<svcname>` | Attacker grants self modify rights, changes binary path. |
| **Credential dumping (SAM/LSA)** | Extracts password hashes from the SAM database. | `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` | Tools like Mimikatz interact with this to dump credentials. |
| **Data hiding (MuiCache abuse)** | Stores malicious payload/data in a low-visibility key to evade signature-based detection. | `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\Shell\MuiCache` | Malware hides configuration/payload data here. |
| **Lateral movement prep (Firewall disable)** | Disables firewall rules ahead of lateral movement. | `HKLM\Software\Policies\Microsoft\WindowsFirewall\DomainProfile` | Attacker deletes this key to disable firewall rules. |
| **Recon via Uninstall key enumeration** | Remote/local query of installed software to find exploitable tools/versions. | `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` | Script queries this key to profile the target. |
| **Application whitelisting bypass** | Modifies whitelisting/AppLocker (Safer) keys so the malicious binary is allowed to run. | `HKLM\SOFTWARE\Policies\Microsoft\Windows\Safer\CodeIdentifiers` | Malware whitelists its own executable. |
| **C2 config storage** | Stores command-and-control server addresses / config for dynamic updating. | `HKCU\Software\[Malware Name]\Settings` | Trojan stores C2 addresses to update behavior without a file drop. |

---

## 🔷 Registry Auditing Recommendations *(MalwareArchaeology / LOG-MD)*

**Why audit the registry:** autorun locations are the #1 place attackers establish persistence. Enabling auditing on these keys generates **Event ID 4657** (registry value modified — the key one to alert on) and **4663** (object access attempt — noisy, filter out for registry-only unless also using file auditing) in the **Security log**.

| Setting | Recommendation |
|---|---|
| Prerequisite | Enable object access auditing per the "Windows Logging Cheat Sheet" baseline before registry auditing will generate events. |
| Security log size | Increase to 1 GB (1,000,000 KB) or larger — registry auditing significantly increases log volume; aim to retain ~7 days locally. |
| Audit access types to select | **Set Value** (value changes), **Create Subkey**, **Delete**, **Write DAC** (permission changes), **Write Owner** (ownership changes) |
| Apply-to scope | "This Key Only" for narrow keys; "This Key and Subkeys" for autorun-style keys — be cautious, subkey auditing can generate heavy noise. |
| How to set (GUI) | Regedit → right-click key → Permissions → Advanced → Auditing → Add → Principal: **Everyone** → check desired access types. |
| How to set at scale | Security Template applied via Group Policy/secedit (best for many systems), or a PowerShell script for per-user HKCU keys (HKCU requires the logged-on user's SID, so it can't be set via a security template alone). |

**High-value keys recommended for auditing** *(superset of the Persistence table above — includes noisier/less common entries worth watching)*:

- `HKLM\Software\Microsoft\WBEM\CIMOM` *(noisy, but detects WMI-based attacks)*
- `HKLM\System\CurrentControlSet\Control\Lsa`
- `HKLM\System\CurrentControlSet\Control\SecurityProviders\SecurityProviders\WDigest`
- `HKLM\System\CurrentControlSet\Control\Terminal Server\Wds\rdpwd`
- `HKLM\System\CurrentControlSet\Control\Terminal Server\AddIns`
- `HKLM\System\CurrentControlSet\Services` *(watch for new service entries)*
- `HKLM\Software\Classes\CLSID` *(watch for newly added CLSIDs)*
- `HKLM\Software\Microsoft\Cryptography\OID\...\{SIP Guid}` *(code-signing hijack indicators)*
- `HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit` *(command-line logging config)*
- `HKLM\Software\Policies\Microsoft\PowerShell` *(PowerShell log settings)*
- `HKLM\System\CurrentControlSet\Control\CrashControl` *(DumpFile changes)*
- `HKLM\System\CurrentControlSet\Control\SafeBoot`
- `HKLM\System\CurrentControlSet\Services\SysmonDrv` *(if using Sysmon — watch for tampering)*
- Root certificate stores (all under `...\SystemCertificates\{Root,AuthRoot,CA}\Certificates`, both HKCU and HKLM) — malicious root CA installation

**Exclude from auditing (high noise, low value):**
`Tcpip`, `VSS`, `Netlogon`, `BITS`, `WmiApRpl`, `SharedAccess\Epoch(2)`, `SharedAccess\Parameters\FirewallPolicy`, `rdyboost\Parameters` (all under `HKLM\SYSTEM\CurrentControlSet\services\`).

---

## 🧰 Tools Reference

| Tool | Use |
|---|---|
| **Registry Explorer / RECmd** (Eric Zimmerman) | General-purpose offline registry hive viewer/parser |
| **ShellBags Explorer** | Parse ShellBags (folder browsing history) |
| **AmcacheParser** | Parse Amcache.hve |
| **AppCompatCacheParser** | Parse ShimCache/AppCompatCache |
| **RegRipper** | Plugin-based registry artifact extraction |
| **USBDeviceForensics** | USB device history parsing |
| **Autoruns (Sysinternals)** | Live-system autorun location enumeration |
| **LECmd.exe** | Parse .lnk (shortcut) files |
| **PECmd.exe** | Parse Prefetch files |
| **ESEDatabaseView (NirSoft)** | Parse ESE databases (Windows Search `Windows.edb`, ThumbCache mapping) |
| **thumbcache_viewer / thumbs_viewer** | View ThumbCache databases |
| **Rifiuti / rifiuti-vista** | Parse Recycle Bin (INFO2 / $I,$R files) |
| **Log-MD** | Audits local log/registry settings against this cheat sheet's recommendations |

---

## 📚 Related (Non-Registry) DFIR Artifacts Worth Correlating

These live on disk, not in the registry, but are commonly investigated alongside it:

| Artifact | Location | Value |
|---|---|---|
| **.lnk files** | `%USERPROFILE%\AppData\Roaming\Microsoft\Windows\Recent`, `...\Downloads` | Target path, volume serial, MAC times, network share name |
| **JumpLists** | `...\Recent\AutomaticDestinations` (OS-created), `...\CustomDestinations` (user-pinned) | App usage / file access history |
| **ThumbCache** | `%USERPROFILE%\AppData\Local\Microsoft\Windows\Explorer` | Deleted picture evidence (thumbcache_32.db, thumbcache_256.db) |
| **Volume Shadow Copies** | via `vssadmin.exe list shadows` | Recover files/registry keys/logs from a point-in-time snapshot; max 5% of volume size |
| **File History** | `...\AppData\Local\Microsoft\Windows\FileHistory\{Data,Configuration}` | Backup history: directories backed up, PC name, backup destination, user ID |
| **Windows Search index** | `%ProgramData%\Microsoft\Search\Data\Applications\Windows\Windows.edb` | Search keyword + timestamp history |
| **$Recycle.Bin** | `$Recycle.Bin\<SID>\` — `$I*` (metadata) / `$R*` (raw content) files | Deleted file recovery + deletion metadata |

---

## 📚 References
- 13Cubed — [youtube.com/13cubed](https://www.youtube.com/13cubed) (Registry Cheat Sheet v1.6)
- MalwareArchaeology — [MalwareArchaeology.com](https://www.malwarearchaeology.com) / [Log-MD.com](https://www.log-md.com) (Registry Auditing Cheat Sheet, Aug 2019 v2.5)
- Windows Registry Attacks reference — [linkedin.com/in/harunseker](https://www.linkedin.com/in/harunseker/)
