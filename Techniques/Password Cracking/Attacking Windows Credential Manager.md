
## Overview

- *Credential Manager* stores credentials relevant to other systems and websites:
	- `%UserProfile%\AppData\Local\Microsoft\Vault\`
	- `%UserProfile%\AppData\Local\Microsoft\Credentials\`
	- `%UserProfile%\AppData\Roaming\Microsoft\Vault\`
	- `%ProgramData%\Microsoft\Vault\`
	-`%SystemRoot%\System32\config\systemprofile\AppData\Roaming\Microsoft\Vault\`

- Each vault has a `Policy.vpol` that contains AES keys to encrypt the credentials 
