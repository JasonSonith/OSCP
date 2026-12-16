---
<<<<<<< HEAD
title: Hashcat
type: note
permalink: oscp/techniques/password-cracking/hashcat
---
=======
permalink: oscp/techniques/password-cracking/hashcat
title: Hashcat
type: note
---

>>>>>>> origin/main

## General Hashcat syntax
```bash
hashcat -a 0 -m 0 <hashes> [wordlist, rule, mask, ...]
```
- `-a` is the attack mode
- `-m` hash type
- `[wordlist, rule, mask, ...]` is a placeholder for additional arguments that depend on the attack mode

#### Different Hash Types in Hashcat
```bash
hashcat --help
```
- `hashid -m <hash>` can also be used to identify the hash type

---

## Attack Modes

#### Dictionary (`-a`)
```bash
hashcat -a 0 -m <HASHTYPE> <HASH> <WORDLIST>
```
- User provides hashtype and wordlist info for this attack for bruteforcing against a wordlist

#### Mask Attack
- Used to define characteristics of the passwords like how many characters it is, how many numbers there are, etc

#### General Syntax (`-a 3`) of mask attack
```bash
hashcat -a 3 -m 0 <HASH> <CHARSETS>
```

#### Charset Table
| Symbol | Charset                             |
| ------ | ----------------------------------- |
| ?l     | abcdefghijklmnopqrstuvwxyz          |
| ?u     | ABCDEFGHIJKLMNOPQRSTUVWXYZ          |
| ?d     | 0123456789                          |
| ?h     | 0123456789abcdef                    |
| ?H     | 0123456789ABCDEF                    |
| ?s     | «space»!"#$%&'()*+,-./:;<=>?@[]^_`{ |
| ?a     | ?l?u?d?s                            |
| ?b     | 0x00 - 0xff                         |
- `'?u?l?l?l?l?d?s'` is 1 capital letter, 4 lowercase, 1 digit, 1 special character

---

## Rulesets

#### Seeing Different Types of Rules
```bash
ls -la /usr/share/hashcat/rules
```
- Rules are used to perform modifications to password and generate more guesses
- `best64.rule` can be used to generate 64 different password word modifications

#### Using Ruleset
```bash
hashcat -a 0 -m 0 1b0556a75770563578569ae21392630c /usr/share/wordlists/rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```