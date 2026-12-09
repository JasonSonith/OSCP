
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

---

## Rulesets

#### Seeing Different Types of Rules
```bash

```
