
## Overview

- *Credential Manager* stores credentials relevant to other systems and websites:
	- `%UserProfile%\AppData\Local\Microsoft\Vault\`
	- `%UserProfile%\AppData\Local\Microsoft\Credentials\`
	- `%UserProfile%\AppData\Roaming\Microsoft\Vault\`
	- `%ProgramData%\Microsoft\Vault\`
	-`%SystemRoot%\System32\config\systemprofile\AppData\Roaming\Microsoft\Vault\`

- Each vault has a `Policy.vpol` that contains AES keys to encrypt the credentials 


#### Two Types of Credentials Windows Stores

|Name|Description|
|---|---|
|Web Credentials|Credentials associated with websites and online accounts. This locker is used by Internet Explorer and legacy versions of Microsoft Edge.|
|Windows Credentials|Used to store login tokens for various services such as OneDrive, and credentials related to domain users, local network resources, services, and shared directories.|

#### Exporting Windows Vaults
```cmd
rundll32 keymgr.dll,KRShowKeyMgr
```

---

## Enumerating Credentials With Cmdkey

#### List Currently Stored Credentials
```cmd
C:\Users\sadams>cmdkey /list

Currently stored credentials:

    Target: WindowsLive:target=virtualapp/didlogical
    Type: Generic
    User: 02hejubrtyqjrkfi
    Local machine persistence

    Target: Domain:interactive=SRV01\mcharles
    Type: Domain Password
    User: SRV01\mcharles
```

#### Meaning of Stored Credentials

| Key             | Value                                                                                                                                                      |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Target          | The resource or account name the credential is for. This could be a computer, domain name, or a special identifier.                                        |
| Type            | The kind of credential. Common types are `Generic` for general credentials, and `Domain Password` for domain user logons.                                  |
| User            | The user account associated with the credential.                                                                                                           |
| Persistence<br> | Some credentials indicate whether a credential is saved persistently on the computer; credentials marked with `Local machine persistence` survive reboots. |

#### Using `runas` to impersonate stored user
```cmd
runas /savecred /user:SRV01\mcharles cmd
```

---
## Extracting Credentials with Mimikatz

![[Pasted image 20261228170956.png]]

- `sekurlsa::credman` uses `sekurlsa` module to dump credentials  cached in LSASS