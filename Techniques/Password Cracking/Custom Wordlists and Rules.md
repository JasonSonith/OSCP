---
permalink: oscp/techniques/password-cracking/untitled
title: Untitled
type: note
---
## Custom Rules syntax
|**Function**| **Description**                                  |
|---|---|
|`:`| Do nothing                                       |
|`l`| Lowercase all letters                            |
|`u`| Uppercase all letters                            |
|`c`| Capitalize the first letter and lowercase others |
|`sXY`| Replace all instances of X with Y                |
|`$!`| Add the exclamation character at the end         |

#### Creating a Custom Rule
```bash
SonithGT@htb[/htb]$ cat custom.rule

:
c
so0
c so0
sa@
c sa@
c sa@ so0
$!
$! c
$! so0
$! sa@
$! c so0
$! c sa@
$! so0 sa@
$! c so0 sa@
```

#### Using a custom rule on a password
```bash
hashcat --force password.list -r custom.rule --stdout | sort -u > mut_password.list
```
- `mut_password.list` becomes the password list of all the mutations that `custom.list` applied to `password.list`
- One of the best rulesets for hashcat is `best64.rule`

---

## Generating Wordlists using CeWL
```bash
cewl <WEBSITE> -d <DEPTH:INT> -m <MINIMUM LENGTH OF WORD:INT> --lowercase -w <WORDLIST TO SAVE IT AS>
```
- `cewl` spiders a web application and extracts unique words that could be passwords


---

## Creating Password list and making viable passwords

```bash
hashcat --stdout -a 1 <left_wordlist> <right_wordlist> > <output file>
```
- `-a 1` is combination mode
- `--stdout` generate password candidates directory to terminal

#### Using awk to grab password of certain length
```bash
awk 'length($0) >= <INT PASSWORD LENGTH>' <INPUT PASSWORD FILE> > <OUTPUT PASSWORD FILE>
```