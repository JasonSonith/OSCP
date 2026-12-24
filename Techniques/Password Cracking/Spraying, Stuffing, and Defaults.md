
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

