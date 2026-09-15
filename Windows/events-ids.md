# 🪟 Windows Event ID Cheat Sheet for DFIR

A consolidated reference of Windows Event IDs, organized by **log location** so you know exactly where to look during an investigation. 

---

## 🔐 1. Security Log
*Event Viewer: `Windows Logs > Security`* <br>
*File: `C:\Windows\System32\winevt\Logs\Security.evtx`*

### 🔑 Authentication & Logon Events

| Event ID | Description |
|---|---|
| **4624** | Successful logon (see Logon Type Codes below) |
| **4625** | Failed logon |
| **4634** | Logoff |
| **4647** | User-initiated logoff (replaces 4634 for Interactive/RemoteInteractive logons) |
| **4648** | Logon using explicit credentials (RunAs) |
| **4672** | Special privilege logon (Admin / SYSTEM) |
| **4776** | NTLM credential validation attempt (DC validates credentials) |
| **4768** | Kerberos TGT request (AS-REQ) |
| **4769** | Kerberos service ticket request (TGS-REQ) — also relevant to Pass-the-Ticket abuse |
| **4771** | Kerberos pre-authentication failed |
| **4740** | Account locked out |

### 👤 Account Management & Privilege Escalation

| Event ID | Description |
|---|---|
| **4720** | User account created |
| **4722** | User account enabled |
| **4723** | User attempted to change password |
| **4724** | Password reset (admin action) |
| **4725** | User account disabled |
| **4726** | User account deleted |
| **4738** | User account changed |
| **4756** | User added to privileged group |
| **4757** | User removed from privileged group |
| **4673** | Privileged service was called |
| **4674** | Operation performed on a privileged object |
| **4798** | A user's local group membership was enumerated |
| **4799** | A security-enabled local group membership was enumerated |

### ⚙️ Process Creation, Execution & Persistence

| Event ID | Description |
|---|---|
| **4688** | New process created (requires process creation auditing; some processes logged by default) |
| **4689** | Process exited |
| **4697** | Service installed (Security log equivalent of System log 7045) |
| **4698** | Scheduled task created (requires auditing) |
| **4699** | Scheduled task deleted |
| **4700** | Scheduled task enabled |
| **4701** | Scheduled task disabled |

### 🌐 Network Access & Lateral Movement

| Event ID | Description |
|---|---|
| **5140** | Network share accessed |
| **5145** | Network share object access check (detailed file share access) |
| **5156** | Allowed network connection (Windows Filtering Platform) |
| **5157** | Blocked network connection (Windows Filtering Platform) |
| **4649** | Replay attack detected |

### 🛡️ Security Policy & Tampering

| Event ID | Description |
|---|---|
| **1102** | Security log cleared ⚠️ |
| **4719** | Audit policy changed |
| **4732** | User added to security-enabled local group |
| **4733** | User removed from security-enabled local group |
| **4735** | Security-enabled local group modified |
| **4737** | Security-enabled global group modified |
| **4764** | Group type changed / group deleted |

---

## 🛠️ 2. System Log
*Event Viewer: `Windows Logs > System`*  <br>
*File: `C:\Windows\System32\winevt\Logs\System.evtx`*

| Event ID | Description |
|---|---|
| **7022** | Service hung on startup |
| **7030** | Service marked as interactive (potential persistence indicator) |
| **7034** | A service terminated unexpectedly (has done so *y* times) |
| **7035** | Service control sent (start / stop / restart) |
| **7036** | Service entered the running or stopped state |
| **7040** | Service startup type changed |
| **7045** | A new service was installed in the system (System log equivalent of Security log 4697) |
| **7009** | Timeout reached waiting for a service to connect |
| **104** | Log file was cleared (shows for System, Application, and other non-Security logs) ⚠️ |

---

## 🧩 3. Application Log
*Event Viewer: `Windows Logs > Application`*
*File: `C:\Windows\System32\winevt\Logs\Application.evtx`*

### General Application Events

| Event ID | Description |
|---|---|
| **1000** | Application Error* |
| **1002** | Application Hang* |

> \* Third-party software (e.g., antivirus) can also write to this log — don't assume every entry is native Windows.

### 🛡️ Windows Defender / Antivirus (also written to Application log)

| Event ID | Description |
|---|---|
| **1116** | Malware or potentially unwanted software detected |
| **1117** | Antimalware platform took action on detected threat |
| **1118** | Malware removed |
| **5007** | Windows Defender configuration changed |

### ESENT Provider (Database Engine)

| Event ID | Description |
|---|---|
| **216** | Database location change detected |
| **325** | Database engine created a new database |
| **326** | Database engine attached a database |
| **327** | Database engine detached a database |

---

## 📜 4. Operational / Specialized Logs
*Event Viewer: `Applications and Services Logs > Microsoft > Windows > [Component] > Operational`*  <br>
*Files: `C:\Windows\System32\winevt\Logs\` — operational logs use `%4` in place of `/` in the filename (e.g., `Microsoft-Windows-PowerShell%4Operational.evtx`)*

### 💻 Windows PowerShell
*File: `C:\Windows\System32\winevt\Logs\Windows PowerShell.evtx`*

| Event ID | Description |
|---|---|
| **400** | Engine state changed from None to Available (PowerShell session started) |
| **600** | Provider "x" started |
| **4103** | PowerShell Module Logging — records cmdlets and parameters executed |
| **4104** | PowerShell Script Block Logging — records full script content executed |
| **4105** | PowerShell command started |
| **4106** | PowerShell command completed |

### 💻 Microsoft-Windows-PowerShell/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-PowerShell%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **4104** | Creating Scriptblock text — full script block logged*(enabled by default in PowerShell v5+ for scripts flagged as potentially malicious, logged as warnings)* |

### 🗓️ Microsoft-Windows-TaskScheduler/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-TaskScheduler%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **106** | User *x* registered a new Task Scheduler task *y* |
| **141** | User *x* deleted Task Scheduler task *y* |
| **100** | Task Scheduler started instance of task *y* for user *z* |
| **102** | Task Scheduler successfully finished instance of task *y* for user *z* |

### 🛡️ Microsoft-Windows-Windows Defender/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-Windows Defender%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **1116** | Antimalware platform detected malware or potentially unwanted software |
| **1117** | Antimalware platform took action to protect the system |

### 🖥️ Microsoft-Windows-TerminalServicesLocalSessionManager/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-TerminalServices-LocalSessionManager%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **21** | RDS: Session logon succeeded |
| **22** | RDS: Shell start notification received |
| **23** | RDS: Session logoff succeeded |
| **24** | RDS: Session has been disconnected |
| **25** | RDS: Session reconnection succeeded |

### 🖥️ Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-TerminalServices-RemoteConnectionManager%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **1149** | RDS: User authentication succeeded* *(⚠️ occurs BEFORE actual authentication — only confirms a successful network connection, not a successful logon)* |

### 🖥️ Microsoft-Windows-TerminalServices-RDPClient/Operational
*File: `C:\Windows\System32\winevt\Logs\Microsoft-Windows-TerminalServices-RDPClient%4Operational.evtx`*

| Event ID | Description |
|---|---|
| **1029** | `Base64(SHA256(UserName))` hash logged *(created on the SOURCE/initiating machine; contains a hash of the username used to connect out)* |

---

## 🔢 Logon Type Codes (for Event ID 4624 / 4625)

| Type | Description |
|---|---|
| **2** | Console (interactive, local) |
| **3** | Network |
| **4** | Batch (Scheduled Tasks) |
| **5** | Windows Service |
| **7** | Screen Lock/Unlock |
| **8** | Network (Cleartext Logon) |
| **9** | Alternate Credentials Specified (RunAs) |
| **10** | Remote Interactive (RDP) |
| **11** | Cached Credentials (e.g., logon with cached creds, offline DC) |
| **12** | Cached Remote Interactive (RDP, similar to Type 10) |
| **13** | Cached Unlock (similar to Type 7) |

---

## 🧰 Querying Events

### CMD (`wevtutil`)

**Last 3 successful logons (4624), most recent first:**
```
wevtutil qe Security /c:3 /rd:true /f:text /q:"*[System [(EventID=4624)]]"
```

**Failed logons (4625):**
```
wevtutil qe Security /c:10 /rd:true /f:text /q:"*[System [(EventID=4625)]]"
```

**Multiple Event IDs at once (e.g., process creation 4688 or scheduled task creation 4698):**
```
wevtutil qe Security /rd:true /f:text /q:"*[System [(EventID=4688) or (EventID=4698)]]"
```

**Query the System log for new service installs (7045):**
```
wevtutil qe System /rd:true /f:text /q:"*[System [(EventID=7045)]]"
```

**Query PowerShell Script Block Logging (4104) from the operational log:**
```
wevtutil qe "Microsoft-Windows-PowerShell/Operational" /rd:true /f:text /q:"*[System [(EventID=4104)]]"
```

**Export matching events to a file:**
```
wevtutil qe Security /rd:true /f:text /q:"*[System [(EventID=1102)]]" > cleared_logs.txt
```

**List general info about a log (record count, size, retention):**
```
wevtutil gli Security
```

**Query a log on a remote machine:**
```
wevtutil qe Security /r:REMOTEHOST /u:DOMAIN\User /rd:true /f:text /q:"*[System [(EventID=4624)]]"
```

### PowerShell (`Get-WinEvent`)

**Single Event ID, most recent 2 records, full detail:**
```powershell
Get-WinEvent -FilterHashTable @{logname='security';ID=4624;} -MaxEvents 2 | Format-List *
```

**Multiple Event IDs in one query:**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Security'; ID=4624,4625,4634} -MaxEvents 50
```

**Filter by a time window (e.g., last 24 hours):**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Security'; ID=4625; StartTime=(Get-Date).AddDays(-1)}
```

**Filter by specific date range:**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Security'; ID=4720; StartTime='2026-09-01'; EndTime='2026-09-15'}
```

**Query an Operational log (e.g., PowerShell Script Block Logging):**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Microsoft-Windows-PowerShell/Operational'; ID=4104} -MaxEvents 20
```

**Query Task Scheduler operational log for new tasks (106):**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Microsoft-Windows-TaskScheduler/Operational'; ID=106}
```

**Pull only key fields into a table (faster to scan than Format-List):**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Security'; ID=4624} -MaxEvents 20 |
    Select-Object TimeCreated, Id, @{n='Account';e={$_.Properties[5].Value}}, @{n='LogonType';e={$_.Properties[8].Value}} |
    Format-Table -AutoSize
```

**Export results to CSV for timeline analysis:**
```powershell
Get-WinEvent -FilterHashTable @{LogName='Security'; ID=4624,4625} |
    Export-Csv -Path C:\DFIR\logon_events.csv -NoTypeInformation
```

**Query a remote host (requires WinRM/appropriate permissions):**
```powershell
Get-WinEvent -ComputerName REMOTEHOST -FilterHashTable @{LogName='Security'; ID=4624} -Credential (Get-Credential)
```

**Search event message text with XPath (e.g., a specific account name in 4624):**
```powershell
Get-WinEvent -LogName Security -FilterXPath "*[System[EventID=4624]] and *[EventData[Data[@Name='TargetUserName']='jdoe']]"
```

**Legacy alternative (`Get-EventLog` — Security log only, faster on older systems, deprecated in newer PowerShell):**
```powershell
Get-EventLog -LogName Security -InstanceId 4624 -Newest 10
```

---

## 📚 References
- [Microsoft: Appendix L – Events to Monitor](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- [Microsoft: wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil)
- [Microsoft: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.4)
- [Microsoft: Creating Get-WinEvent queries with FilterHashtable](https://learn.microsoft.com/en-us/powershell/scripting/samples/creating-get-winevent-queries-with-filterhashtable?view=powershell-7.4)
- [13Cubed — youtube.com/13cubed](https://www.youtube.com/13cubed) (source cheat sheets, incl. RDP Event Log Forensics flowchart)
