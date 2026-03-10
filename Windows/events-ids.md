
# 📝 Windows Event IDs Cheat Sheet 

## 🔐 1. Windows Security Log

#### 🔑 Authentication & Logon Events

| Event ID | Description |
|--------|------------|
| **4624** | Successful logon |
| **4625** | Failed logon |
| **4634** | Logoff |
| **4648** | Logon using explicit credentials |
| **4672** | Special privilege logon (Admin / SYSTEM) |
| **4776** | NTLM credential validation attempt |
| **4768** | Kerberos TGT request (AS-REQ) |
| **4769** | Kerberos service ticket request (TGS-REQ) |
| **4771** | Kerberos pre-authentication failed |
| **4740** | Account locked out |

---

#### 👤 Account Management & Privilege Escalation

| Event ID | Description |
|--------|------------|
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

---

#### ⚙️ Process Creation, Execution & Persistence

| Event ID | Description |
|--------|------------|
| **4688** | New process created |
| **4689** | Process exited |
| **4697** | Service installed |
| **4698** | Scheduled task created |
| **4699** | Scheduled task deleted |
| **4700** | Scheduled task enabled |
| **4701** | Scheduled task disabled |

---

#### 🌐 Network Access & Lateral Movement

| Event ID | Description |
|--------|------------|
| **5140** | Network share accessed |
| **5145** | Network share object checked |
| **5156** | Allowed network connection |
| **5157** | Blocked network connection |
| **4649** | Replay attack detected |
| **4769** | Kerberos ticket abuse (Pass-the-Ticket) |
| **4776** | NTLM authentication (relay detection) |

---

#### 🛡️ Security Policy & Tampering

| Event ID | Description |
|--------|------------|
| **1102** | Security log cleared |
| **4719** | Audit policy changed |
| **4732** | User added to security group |
| **4733** | User removed from security group |
| **4735** | Security group modified |
| **4737** | Local group modified |
| **4764** | Group deleted |

<br>

## 🛠️ 2. Windows System Log

#### ⚙️ Service Control Manager (SCM)

| Event ID | Description                                  
| -------- | --------------------------------------------- |
| **7022** | Service hung on startup                       |     
| **7030** | Service marked as interactive (persistence)   |     
| **7035** | Service control sent (start / stop / restart) |     
| **7036** |  Service entered the running or stopped state |    
| **7040** | Service startup type changed                  |     
| **7045** | A service was installed in the system         |     

<br>

## 🧩 3. Windows Application Log

#### 🛡️ Windows Defender / Antivirus

| Event ID | Description |
|--------|------------|
| **1116** | Malware detected and action taken |
| **1117** | Malware detected but no action taken |
| **1118** | Malware removed |
| **5007** | Windows Defender configuration changed |

<br>

## 💻 4. PowerShell Operational Log

| Event ID | Description |
|--------|------------|
| **4103** | PowerShell **Module Logging** (records cmdlets and parameters executed) |
| **4104** | PowerShell **Script Block Logging** (records full script content executed) |
| **4105** | PowerShell **Command started** |
| **4106** | PowerShell **Command completed** |


---
#### Using CMD: 
`wevtutil qe Security /c:3 /rd:true /f:text /q:"*[System [(EventID=4624)]]"`
#### Using PowerShell: 
 `Get-WinEvent -FilterHashTable @{logname='security';ID=4624;} -MaxEvents 2 | Format-List *`
 
#### Reference : 
- https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil
- https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-7.4
- https://learn.microsoft.com/en-us/powershell/scripting/samples/creating-get-winevent-queries-with-filterhashtable?view=powershell-7.4



