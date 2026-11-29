---
permalink: oscp/techniques/metasploit/untitled-1
title: Untitled
type: note
---

## Overview
- Metasploit can store info of Target through metasploits `PostgreSQL` database 
- Database can be queried directly to see things such as which machine is running smb

---

## Setting up the Database

#### Finding Status of PostgreSQL
```bash 
sudo service postgresql status
```

#### Start PostgreSQL
```bash
sudo systemctl start postgresql
```

#### Initiating the Database in Msf
```bash
sudo msfdb init
```

#### Connect to Database
```bash
sudo msfdb run
```

#### If Database is configured and password is not changable
1) `msfdb reinit`
2) `cp /usr/share/metasploit-framework/config/database.yml ~/.msf4/`
3) `sudo service postgresql restart`
4) `msfconsole -q`
5) In msf: `db_status`

#### Database Options
```bash
msf6 > help database
```

---

## Using the Database

#### Workspaces (Projects/folders)
```bash
msf6 > workspace
```

#### Creating Workspace
```bash
msf6 > workspace -a <WORKSPACE NAME>
```

#### Use workspace
```bash
msf6 > workspace <WORKSPACE NAME>
```

#### Workspace help commands
```bash
msf6 > workspace -h
```

---

## Importing Scan Results

#### Importing stored Nmap Scan
```bash
msf6 db_import <TARGET>.xml
```
- `xml` is preferred for `db_import`

---

## Using NMAP inside MSFconsole

MSF - NMAP
```bash
msf6 > db_nmap -sV -sS <IP>
```
- Use `hosts` and `services` after nmap scan to see hosts and services scanned

---

## Data Backup

MSF - DB Export help commands
```bash
msf6 > db_export -f xml <DIRECTORY TO SAVE RESULTS>
```
- Allows us to export information stored in the msf database
- Same file can be imported later through `db_import <DIRECTORY OF SAVED RESULTS>`

---

## Hosts

#### Hosts help command 
```bash
msf6 > hosts -h
```

#### Useful options

| Command                    | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| `hosts`                    | Display all stored hosts                  |
| `hosts -a <IP>`            | Manually add a host                       |
| `hosts -d <IP>`            | Delete a host                             |
| `hosts -u`                 | Only display hosts marked as up           |
| `hosts -c address,os_name` | Only display specific columns             |
| `hosts -S Windows`         | Filter results containing Windows         |
| `hosts -o hosts.csv`       | Export the host table to a CSV file       |
| `hosts -R`                 | Set `RHOSTS` to the returned IP addresses |

---

## Services

#### Useful Options

| Command                    | Purpose                                                   |
| -------------------------- | --------------------------------------------------------- |
| `services`                 | Display all stored services                               |
| `services -p 445`          | Display services running on port 445                      |
| `services -s ssh`          | Display SSH services                                      |
| `services -r tcp`          | Filter by TCP protocol                                    |
| `services -u`              | Only display services marked as up                        |
| `services -S Apache`       | Search for services containing Apache                     |
| `services -o services.csv` | Export services to a CSV file                             |
| `services -p 445 -R`       | Populate `RHOSTS` with hosts running services on port 445 |

---

## Credentials
- `creds` command displays authenticated credentials stored in metasploits database

#### Types of Credentials

| Type     | Description                                                |
| -------- | ---------------------------------------------------------- |
| Password | Plaintext password                                         |
| NTLM     | Windows authentication hash                                |
| SSH key  | Private key used for SSH authentication                    |
| Postgres | PostgreSQL authentication hash                             |
| Hash     | Other password hashes                                      |
| Realm    | Authentication context, such as an Active Directory domain |


#### Useful Commands

| Command              | Purpose                                      |
| -------------------- | -------------------------------------------- |
| `creds`              | Display all stored credentials               |
| `creds -u admin`     | Filter by username                           |
| `creds -p 445`       | Display credentials associated with port 445 |
| `creds -s ssh,smb`   | Filter by service                            |
| `creds -t ntlm`      | Display NTLM hashes                          |
| `creds -o creds.csv` | Export credentials to CSV                    |
| `creds -v`           | Display full, untruncated hashes             |

---
## Loot

- `loot` command displays and manages files and data collected from target machines during a pentest
- Examples include `/etc/passwd`, `/etc/shadow`, windows password hash dumps, config files, database dumps, and other files

#### **Useful commands**

|Command|Purpose|
|---|---|
|`loot`|Display all collected loot|
|`loot 192.168.1.10`|Display loot from a specific host|
|`loot -t linux.shadow`|Filter by loot type|
|`loot -S password`|Search stored loot entries|
|`loot -d 192.168.1.10`|Delete loot associated with a host|
