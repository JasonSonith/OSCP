---
title: Spraying, Stuffing, and Defaults
type: note
permalink: oscp/techniques/password-cracking/spraying-stuffing-and-defaults
---

## Password Spraying
- attempting brute force of single password against many user accounts

#### Password Spraying using `netexec`
```bash
netexec <PROTOCOL> <IP OR SUBNET> -u <USERNAME LIST> -p '<PASSWORD>' 
```

---

## Credential Stuffing
- Attacker uses stolen creds from one service to use it on another service

#### Using `hydra` for credential stuffing
```bash
hydra -C <USERNAME LIST> <PROTOCOL>://<IP>
```

---

## Default Credentials

#### Installing Default Credential Cheatsheet
```bash
pip3 install defaultcreds-cheat-sheet
```
- This is basically a wordlist of default credentials that came be aimed at any type of service

#### Using Default Credential Cheat sheet
```bash
creds search <PRODUCT>
```
- This will output a list of usernames and passwords that can used against the service or product 

#### Common Router Brand Default Credentials

| **Router Brand** | **Default IP Address**                        | **Default Username** | **Default Password** |
| ---------------- | --------------------------------------------- | -------------------- | -------------------- |
| 3Com             | [http://192.168.1.1](http://192.168.1.1/)     | admin                | Admin                |
| Belkin           | [http://192.168.2.1](http://192.168.2.1/)     | admin                | admin                |
| BenQ             | [http://192.168.1.1](http://192.168.1.1/)     | admin                | Admin                |
| D-Link           | [http://192.168.0.1](http://192.168.0.1/)     | admin                | Admin                |
| Digicom          | [http://192.168.1.254](http://192.168.1.254/) | admin                | Michelangelo         |
| Linksys          | [http://192.168.1.1](http://192.168.1.1/)     | admin                | Admin                |
| Netgear          | [http://192.168.0.1](http://192.168.0.1/)     | admin                | password             |