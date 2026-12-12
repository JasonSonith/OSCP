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

#### Using ``