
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
- 