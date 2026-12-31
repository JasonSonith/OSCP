
## Overview

- When logging in to a domain-joined PC:
	  1) `lsass.exe` passes credentials to Windows Authentication Packages
	  2) Credentials get routed through NTLM or Kerberos
	  3) Uses Netlogon to send them to AD (Active Directory), `Ntdsa.dll`

- Once PC joins doma