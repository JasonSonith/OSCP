---
permalink: oscp/techniques/password-cracking/untitled-1
title: Untitled
type: note
---


## Looking for encrypted files
```bash
$ for ext in $(echo ".xls .xls* .xltx .od* .doc .doc* .pdf .pot .pot* .pp*");do echo -e "\nFile extension: " $ext; find / -name *$ext 2>/dev/null | grep -v "lib\|fonts\|share\|core" ;done
```

---

## Looking for SSH Keys
```bash
grep -rnE '^\-{5}BEGIN [A-Z0-9]+ PRIVATE KEY\-{5}$' /* 2>/dev/null
```

#### How to see if SSH key is encrypted
```bash
ssh-keygen -yf <PATH TO SSH KEY>
```
- A unencrypted file will produce text no problem

---

## Cracking SSH Keys
#### 1) Using `ssh2john.py` to crack ssh keys
```bash
ssh2john.py <SSH KEY> > ssh.hash
```
- Produces the hash of the file 

#### 2) Run this after running `ssh2john.py`
```bash
john --wordlist=<PATH TO WORDLIST> ssh.hash
```

#### 3) View `ssh.hash` after cracking it to see password
```bash
john ssh.hash --show
```

---

## Cracking `.docx` files

#### 1) Use `office2john.py` to obtain hash
```bash
office2john.py <FILE>.docx > > <FILE TO SAVE HASH>.hash
```

#### 2) Crack hash
```bash
john --wordlist=<WORDLIST FILE> <FILE>.hash
```

#### 3) Show hash
```bash
john <file>.hash --show
```

---
## Searching for other tools to crack other files
```bash
locate *2john*
```