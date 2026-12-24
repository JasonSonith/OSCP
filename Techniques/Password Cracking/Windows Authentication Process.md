
## Diagram
![[Pasted image 20261223232510.png]]
- `WinLogon` is used for security related interactions such as launching `LogonUI`, handling password changes, and locking/unlocking the workstation
	- It is the only process that intercepts login requests 
	- Launches `LogonUI` after login request