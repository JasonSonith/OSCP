---
permalink: oscp/techniques/password-cracking/cracking-protected-archives
title: Cracking Protected Archives
type: note
---

## Cracking Zip Files

#### Using `zip2john`
#### 1) Use `zip2john` to get the hash
```bash
zip2john <ZIP FILE> > zip.hash
```

#### 2) Run `john` on the `zip.hash`
```bash
john --wordlist=rockyou.txt zip.hash
```

---

## Cracking OpenSSL encrypted GZIP files

#### 1) Check if the `gzip` file is password protect
```bash
file <FILE>.gzip
```

#### 2) Check if the password is in a wordlist
```bash
for i in $(cat <WORDLIST>.txt);do openssl enc -aes-256-cbc -d -in GZIP.gzip -k $i 2>/dev/null| tar xz;done
```
- Check if the zip is extracted using `ls` afterwards

---

## Cracking Bit locker-encrypted drives
- *Bitlocker* is a FDE feature for the Windows OS

#### 1) Use `bitlocker2john` to extract all four hashes
```bash
bitlocker2john -i <FILE>.vhd > backup.hashes
```

#### 2) Search `backup.hashes` for first hash
```bash
grep "bitlocker\$0" backup.hashes > backup.hash
```

#### 3) Use hashcat to crack the hash
```bash
hashcat -a 0 -m 22100 <HASH> <WORDLIST>
```

#### 4) Access Encrypted Drive in Windows
![[Pasted image 20261215235434.png]]

#### Accessing in Linux

#### 1) Install `dislocker`
```bash
sudo apt-get install dislocker
```

#### 2) Create two folder to mount the VHD
```bash 
SonithGT@htb[/htb]$ sudo mkdir -p /media/bitlocker 
SonithGT@htb[/htb]$ sudo mkdir -p /media/bitlockermount
```

#### 3) Use `losetup` to attach loop device
```bash
sudo losetup -fP --show <FILE>.vhd
```

#### 4) Use `lsblk` to find `FSTYPE`
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE
```

#### 5) Decrypted Drive using `dislocker`
```bash
sudo dislocker -V /dev/<loop device> -u<PASSWORD> -- /media/bitlocker
```

#### 6) Mount the drive
```bash
sudo mount -o loop /media/bitlocker/dislocker-file /media/bitlockermount
```

#### If the above doesn't work, try mounting with kernel NTFS
```bash
sudo mount -t ntfs3 -o loop,ro /media/bitlocker/dislocker-file /media/bitlockermount
```


#### 7) Access Dislocker Mount
```bash
cd /media/bitlockermount
```


#### Unmounting
1) `sudo umount /media/bitlockermount`
2) `sudo umount /media/bitlocker`
3) Detach loop device `sudo losetup -d /dev/<LOOP>`

#### Seeing active loop devices
```bash
sudo losetup -a
```