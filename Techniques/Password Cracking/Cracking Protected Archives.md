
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

#### 2) 