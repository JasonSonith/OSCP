---
<<<<<<< HEAD
title: John The Ripper
type: note
permalink: oscp/techniques/password-cracking/john-the-ripper
---
=======
permalink: oscp/techniques/password-cracking/john-the-ripper
title: John The Ripper
type: note
---


>>>>>>> origin/main

## Single Cracking Mode

#### Password File found for Single cracking mode
```text
r0lf:$6$ues25dIanlctrWxg$nZHVz2z4kCy1760Ee28M1xtHdGoy0C2cYzZ8l2sVa1kIa8K9gAcdBP.GI6ng/qA4oaMrgElZ1Cb9OeXO4Fvy3/:0:0:Rolf Sebastian:/home/r0lf:/bin/bash
```

- Victim has username `r0lf` real name being `Rolf Sebastian`
- home directory is `/home/r0lf`
- Uses this information to generate candidate passwords

#### Run single cracking mode on the file
```bash
john --single passwd
```

---

## Wordlist Mode

#### Supplying Wordlist
```bash
john --wordlist=<WORDLIST FILE> <hash_file>
```
- Creates a hash of all entries on wordlist and compares it against hash file

---

## Incremental Mode

#### Default Mode
```bash
john --incremental <hash_file>
```
- Builds password guesses from individual guesses 
- Guesses human patterns first and random strings fast

#### Target only numeric PINS/passwrds
```bash
john --incremental=Digits <hash_file>
```

#### Limiting Password Length
```bash
john --incremental=Alnum --min-length=<INT> --max-length=<INT> <hash_file>
```

---

## Identifying Hash Formats

```bash
hashid -j <HASH>
```

---

## Cracking Files

```bash
<tool> <file_to_crack> > <HASH FILE>
```

#### Common tools for cracking files
|**Tool**|**Description**|
|---|---|
|`pdf2john`|Converts PDF documents for John|
|`ssh2john`|Converts SSH private keys for John|
|`mscash2john`|Converts MS Cash hashes for John|
|`keychain2john`|Converts OS X keychain files for John|
|`rar2john`|Converts RAR archives for John|
|`pfx2john`|Converts PKCS#12 files for John|
|`truecrypt_volume2john`|Converts TrueCrypt volumes for John|
|`keepass2john`|Converts KeePass databases for John|
|`vncpcap2john`|Converts VNC PCAP files for John|
|`putty2john`|Converts PuTTY private keys for John|
|`zip2john`|Converts ZIP archives for John|
|`hccap2john`|Converts WPA/WPA2 handshake captures for John|
|`office2john`|Converts MS Office documents for John|
|`wpa2john`|Converts WPA/WPA2 handshakes for John|
#### List all other tools
```bash
locate *2john*
```