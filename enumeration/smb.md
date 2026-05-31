# SMB Enumeration

Tags: `#smb` `#enumeration` `#eJPT`

---

## 1. Basic Enumeration

### List shares (no credentials)

```bash
smbclient -L //IP -N
```

### With credentials

```bash
smbclient -L //IP -U username
smbclient -L //IP -U username%password
```

---

## 2. Connect to a Share

```bash
smbclient //IP/share -N
smbclient //IP/share -U username%password
```

### Commands inside smbclient

```bash
ls              # list files
cd folder       # change directory
get file        # download file
put file        # upload file
mget *          # download everything
```

> In eJPT: look for interesting files — passwords, configs, `.txt`, `.xml`

---

## 3. Advanced Enumeration — smbmap

```bash
smbmap -H IP
```

Shows shares and their permissions (READ, WRITE).

```bash
smbmap -H IP -u username -p password   # with credentials
smbmap -H IP -r share_name             # list share contents
smbmap -H IP -r share_name --download file  # download specific file
```

---

## 4. Brute Force SMB

```bash
hydra -l username -P passwords.txt smb://IP
hydra -L users.txt -P passwords.txt smb://IP
```

---

## 5. enum4linux (Key Tool for eJPT)

```bash
enum4linux -a IP
```

Returns: users, shares, policies, system info.

---

## 6. crackmapexec

```bash
crackmapexec smb IP
crackmapexec smb IP -u username -p password
crackmapexec smb IP -u username -p password --shares
```

---

## 7. impacket

```bash
impacket-smbclient username:password@IP
impacket-psexec username:password@IP      # remote execution (if privileged)
impacket-wmiexec username:password@IP
```

---

## eJPT Exam Flow

```
1. nmap -p 445 IP
2. smbclient -L //IP -N
3. smbmap -H IP
4. enum4linux -a IP
5. Access shares
6. Download files
7. Look for credentials
8. Reuse creds on: SMB / RDP / WinRM
```

---

## Tips

- Always test: anonymous login, guest login
- Target shares named: `Public`, `Users`, `Backup`
- Look for: `.txt`, `.xml`, `.ini`, `.config`
- If share has WRITE permission → try uploading a reverse shell
