
## Overview

- When logging in to a domain-joined PC:
	  1) `lsass.exe` passes credentials to Windows Authentication Packages
	  2) Credentials get routed through NTLM or Kerberos
	  3) Uses Netlogon to send them to AD (Active Directory), `Ntdsa.dll`

- Once PC joins domain, it doesn't ask local SAM, it asks for Domain Controller instead
	- However to login to a local account, use the hostname before the username (Example: `WS01\nameofuser`)

---

## Dictionary attack against AD accounts using NetExec

- Can get rather noisy

