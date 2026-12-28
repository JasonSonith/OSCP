---
title: Attacking LSASS
type: note
permalink: oscp/techniques/password-cracking/attacking-lsass
---

## Overview

- Responsible for enforcing security policies, handling user auth, and storing sensitive credentials in memory
![[Pasted image 20261227181426.png]]

- After logging in, LSASS:
	  1) Caches credentials locally in memory
	  2) Creates an access token
	  3) Enforces Security Policies
	  4) Writes to windows' security log

---

## Dumping LSASS process memory

#### Using Task Manager
![[Pasted image 20261227182731.png]]

1) Open task manager
2) Selectg Processes
3) Find and right click **