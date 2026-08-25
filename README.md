# Hack The Box - Archetype (Write-up & Security Assessment)

## 📌 Executive Summary
 audit and exploitation exercise on the *Archetype* target machine from Hack The Box. The exercise covers initial enumeration via SMB, Remote Code Execution (RCE) via MSSQL xp_cmdshell, PowerShell reverse shell deployment, and privilege escalation through credential harvesting in PowerShell history.

---

## 🛠️ Tools & Technologies
* *Enumeration:* nmap, smbclient / impacket-smbclient
* *Exploitation:* impacket-mssqlclient, xp_cmdshell, PowerShell
* *C2 / Listener:* Netcat (nc), Python HTTP Server
* *Privilege Escalation:* ConsoleHost_history.txt inspection, evil-winrm

---

## 🚀 Execution Lifecycle

### 1. Reconnaissance & SMB Enumeration
* Scanned network ports identifying SMB (445) and MSSQL (1433).
* Enumerated anonymous/guest SMB shares and retrieved credentials from setup/config files.

### 2. Initial Access via MSSQL RCE
* Connected to MSSQL using impacket-mssqlclient with discovered service credentials (sql_svc).
* Re-enabled xp_cmdshell stored procedure to achieve command execution.
* Hosted a custom Invoke-PowerShellTcp.ps1 script via Python HTTP server.
* Downloaded and executed the reverse shell payload to establish a stable interactive session on Netcat port 443.
* *Flag Captured:* user.txt

### 3. Privilege Escalation to Administrator
* Audited user activity logs and artifacts in %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt.
* Recovered cleartext credentials for the Administrator account (MEGACORP_4dm1n!!).
* Authenticated via WinRM using evil-winrm to gain full System/Administrator control.
* *Flag Captured:* root.txt

---

## 🛡️ Remediation & Security Governance Recommendations
* *Disable Unused MSSQL Procedures:* Disable xp_cmdshell globally to prevent command execution from database contexts.
* *Remove Plaintext Credentials:* Enforce policies preventing stored passwords in command history or deployment scripts.
* *Restrict Remote Management:* Secure WinRM endpoints and enforce Network Level Authentication (NLA) along with strong password policies.
