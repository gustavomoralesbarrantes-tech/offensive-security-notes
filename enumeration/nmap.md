# Nmap — Network Reconnaissance

Tags: `#nmap` `#network` `#reconnaissance`

---

## Goal

Discover open ports efficiently without common mistakes.

---

## Host Discovery

```bash
nmap -sn 192.168.1.0/24 | grep -oP '\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'
```

Lists live hosts in a subnet, outputs only IPs.

---

## Key Flags

### `-n` — No DNS Resolution

```bash
nmap -n IP
```

- Skips DNS lookups
- Faster scan
- Less noise
- Always recommended in CTF / HTB

---

### `-Pn` — Skip Ping

```bash
nmap -Pn IP
```

- Assumes host is up without sending ICMP
- Critical: many servers block ICMP, causing nmap to report "host down"

---

### `-sS` — SYN Scan

```bash
nmap -sS IP
```

- Semi-open scan (only sends SYN, never completes handshake)
- Faster and stealthier than full connect scan
- Default professional scan mode

---

## Phase 1 — Full Port Scan

```bash
nmap -sS -p- -n -Pn --open --min-rate 3500 -oG allPorts.txt IP
```

| Flag | Meaning |
|---|---|
| `-sS` | SYN scan |
| `-p-` | All 65535 ports |
| `-n` | No DNS |
| `-Pn` | Skip ping |
| `--open` | Show only open ports |
| `--min-rate 3500` | Minimum packet rate |
| `-oG` | Greppable output format |

### Extract open ports from output

```bash
grep "/open/" allPorts.txt | cut -d "/" -f1 | awk '{print $2}' | tr '\n' ',' | sed 's/,$//'
```

> Note: `-oG` is deprecated in newer Nmap versions but still functional. Prefer `-oN` or `-oX` for modern workflows.

---

## Phase 2 — Service & Version Detection

Once you have the open ports from Phase 1:

```bash
nmap -sC -sV -p PORTS -n -Pn IP
```

| Flag | Meaning |
|---|---|
| `-sC` | Run default NSE scripts |
| `-sV` | Detect service versions |
| `-p` | Specific ports from Phase 1 |

Combined shorthand:

```bash
nmap -sCv -p PORTS -n -Pn IP
```

---

## Mental Flow

```
1. -sS -p- -n -Pn   →  find all open ports
2. -sC -sV           →  identify services and versions
3. Manual research   →  search exploits, misconfigs
```

---

## Port Priority Reference

| Port | First Thought |
|---|---|
| 22 | SSH → try credentials |
| 80/443 | Web → check CMS, upload |
| 21 | FTP → try anonymous login |
| 3306 | MySQL exposed |
| 8080 | Alternate web |
| 139/445 | SMB → enum4linux |
| 25 | SMTP |

---

## Common Beginner Mistake

```bash
nmap IP   # ❌ Wrong
```

This scans only 1000 ports, uses ping, and may miss open ports.

Always start with:

```bash
nmap -sS -p- -n -Pn --min-rate 1000 IP
```
