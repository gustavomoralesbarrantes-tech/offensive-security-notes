# Payloads — Staged vs Non-Staged

Tags: `#payloads` `#metasploit`

---

## Staged Payload

Divided into **2 or more stages**.

**Stage 1 (Stager):** Small, establishes the connection.
**Stage 2:** The actual payload — downloaded after connection is made.

### Advantages
- Small initial size
- Can evade certain controls
- Flexible (dynamic loading)

### Disadvantages
- Depends on network to download Stage 2
- Fails if connection is interrupted mid-delivery

### Naming convention in Metasploit
Uses `/` between payload type and transport:
```
windows/meterpreter/reverse_tcp
```

---

## Non-Staged (Inline) Payload

Everything is sent in **one piece** — no stages.

### Advantages
- No post-connection download needed
- More stable on unreliable networks

### Disadvantages
- Larger initial size
- More detectable in some cases

### Naming convention in Metasploit
Uses `_` between payload type and transport:
```
windows/meterpreter_reverse_tcp
```

---

## Comparison

| Feature | Staged | Non-Staged |
|---|---|---|
| Initial size | Small | Large |
| Post-connection download | Yes | No |
| Network dependency | High | Low |
| Flexibility | High | Medium |

---

## How to Remember

> **Staged:** connects first, loads later (`/` separator).
> **Non-Staged:** sends everything at once (`_` separator).

---

## Practical Selection

- **Stable network, need small initial payload** → Staged
- **Unstable network, need reliability** → Non-Staged
- **Size-constrained buffer overflow** → Staged (smaller stager)
