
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
