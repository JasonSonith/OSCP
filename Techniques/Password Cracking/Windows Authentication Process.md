---
title: Windows Authentication Process
type: note
permalink: oscp/techniques/password-cracking/windows-authentication-process
---

## Diagram
![[Pasted image 20261223232510.png]]
- `WinLogon` is used for security related interactions such as launching `LogonUI`, handling password changes, and locking/unlocking the workstation
	- It is the only process that intercepts login requests 
	- Launches `LogonUI` after login request
	- Passes user credentials to `LSASS` (Local Security Authority Subsystem Service) to authenticate the user

---

## LSASS

- Has multiple modules and governs all parts of authentication process
- Located at `%SystemRoot%\System32\Lsass.exe` 
- Enforces local security policy, authenticates users, and forwards security audit logs to the *Event Log* 

#### LSASS Packages

|**Authentication Packages**|**Description**|
|---|---|
|`Lsasrv.dll`|The LSA Server service both enforces security policies and acts as the security package manager for the LSA. The LSA contains the Negotiate function, which selects either the NTLM or Kerberos protocol after determining which protocol is to be successful.|
|`Msv1_0.dll`|Authentication package for local machine logons that don't require custom authentication.|
|`Samsrv.dll`|The Security Accounts Manager (SAM) stores local security accounts, enforces locally stored policies, and supports APIs.|
|`Kerberos.dll`|Security package loaded by the LSA for Kerberos-based authentication on a machine.|
|`Netlogon.dll`|Network-based logon service.|
|`Ntdsa.dll`|Directory System Agent (DSA) that manages the Active Directory database (ntds.dit), processes LDAP queries, and handles replication between domain controllers. Only loaded on Domain Controllers.|


---

## SAM Database

- `SAM` (Security Account Manager) stores user account credentials
- SAM file is at `%SystemRoot%\system32\config\SAM` (requires system level privileges to use)
- `syskey.exe` is used to protect files against offline cracking because all accounts are encrypted with system generated key

---

## Credential Manager

![[Pasted image 20261223234206.png]]

- Credential Manager is a built in feature in Windows that allows users to store and manage credentials used to access network resources, websites, and applications
- Stored in `C:\Users\[Username]\AppData\Local\Microsoft\[Vault/Credentials]\`

---

## NTDS

- `NTDS` is a database file that stores active directory data such as:
  - User accounts
  - Group accounts
  - Computer Accounts
  - Group Policy Objects
- `NTDS` allows admins to oversee all systems within the organization