---
permalink: oscp/techniques/password-cracking/network-services
title: Network Services
type: note
---



## Using NetExec
- Tool used to crack network services

### Installing NetExec
```bash
sudo apt-get -y install netexec
```


#### NetExec Menu Options
```bash
netexec -h
```

#### NetExec Protocol Specific Help
```bash
netexec <PROTOCOL (EXAMPLE: smb)> -h
```
- also supports `NFS`, `FTP`, `SSH`, `WinRM`, `SMB`, `WMI`, `RDP`, `MSSQL`, `LDAP`, and `VNC`
#### Usage
```bash
netexec <proto> <target-IP> -u <user or userlist> -p <password or passwordlist>
```

---

## Evil-WinRM
- Used to communicate with WinRM

#### Installing Evil-WinRM
```bash
sudo gem install evil-winrm
```

#### Using Evil-WinRM
```bash
evil-winrm -i <target-IP> -u <username> -p <password>
```

---

## Using Hydra to RDP

#### Using Hydra to Brute Force SSH

```bash
hydra -L <USER LIST> -P <PASSWORD LIST> ssh://<TARGET IP>
```

#### Using Hydra to RDP
```bash
hydra -L <USER LIST> -P <PASSWORD LIST> rdp://<TARGET IP>
```
- Use those credentials to RDP to target machine `xfreerdp /v:<target-IP> /u:<username> /p:<password>`

#### Using Hydra for SMB
```bash
hydra -L <USER LIST> -P <PASSWORD LIST> smb://<TARGET IP>
```
- afterwards use Metasploit's `auxiliary/scanner/smb/smb_login` to login to user account
- or use net exec through `netexec smb <TARGET IP> -u "user" -p "password" --shares`
- Using `smbclient`: `smbclient -U user \\\\<TARGET IP>\\SHARENAME`