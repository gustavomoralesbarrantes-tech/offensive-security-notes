# CMS Enumeration

Tags: `#cms` `#web` `#enumeration`

Content Management Systems are frequent targets in pentesting due to outdated plugins, exposed admin panels, and weak credentials.

---

## WordPress

### Why It Matters in Pentesting

WordPress commonly allows:
- User enumeration
- Version leakage
- Vulnerable plugins (most vulns live here, not in core)
- File upload abuse
- Weak credentials
- Exposed backups

A correct recon usually leads directly to RCE.

### Indicators of WordPress

```
/wp-content/
/wp-login.php
xmlrpc.php
<meta name="generator" content="WordPress">
```

### Mental Flow

```
1. Confirm WordPress
2. Enumerate users
3. Identify plugins
4. Search CVEs
5. Exploit
```

### WPScan

```bash
# Basic scan
wpscan --url https://target.com

# Enumerate users
wpscan --url https://target.com --enumerate u

# Enumerate plugins
wpscan --url https://target.com --enumerate p

# Enumerate themes
wpscan --url https://target.com --enumerate t

# Full aggressive scan
wpscan --url https://target.com -e ap,at,cb,dbe,u

# With API token (required for CVE detection)
wpscan --url https://target.com --api-token YOUR_TOKEN

# Brute force
wpscan --url https://target.com -U users.txt -P rockyou.txt
```

| Flag | Meaning |
|---|---|
| `ap` | Vulnerable plugins |
| `at` | Vulnerable themes |
| `cb` | Config backups |
| `dbe` | DB exports |
| `u` | Users |

> Get an API token at [wpscan.com](https://wpscan.com) — without it, CVEs won't be detected.

### Output Priority

1. Valid users
2. Vulnerable plugin
3. Uploadable plugin
4. Old WP version
5. Exposed backup

---

## Drupal

### Why It Matters in Pentesting

Drupal is known for critical RCE vulnerabilities directly in the core:
- **Drupalgeddon**
- **Drupalgeddon2**

> If you find the version → you may have a shell in minutes.

### Indicators of Drupal

```
/user/login
/node
/sites/default/
/CHANGELOG.txt
/core/
<meta name="Generator" content="Drupal">
drupalSettings (in page source or JS)
```

### Mental Flow

```
1. Confirm Drupal
2. Get exact version
3. Search public exploit
4. Attempt direct RCE
```

> Unlike WordPress: **exploit first, credentials second**.

### Enumeration Commands

```bash
# Confirm + fingerprint
whatweb http://IP

# Get exact version (check manually in browser)
http://IP/CHANGELOG.txt
http://IP/core/CHANGELOG.txt

# Nuclei — tech detection
nuclei -u http://IP -etags tech-detect
nuclei -u http://IP -tags drupal

# droopescan — version, modules, endpoints
droopescan scan drupal -u http://IP
```

### Sensitive Files to Check

```
/sites/default/settings.php
/sites/default/files/
/user/register
/user/login
```

> If `CHANGELOG.txt` exists → stop enumerating, search exploit directly.

---

## Joomla

### Indicators of Joomla

```
/administrator/
/components/
/modules/
/templates/
<meta name="generator" content="Joomla">
README.txt (may contain version)
```

### Enumeration Commands

```bash
# General scan
whatweb http://IP

# Joomscan (dedicated tool)
joomscan --url http://IP

# Nuclei
nuclei -u http://IP -tags joomla
```

### Key Targets

- `/administrator/` — admin login panel
- Default credentials: `admin:admin`
- Vulnerable extensions (components/modules)
- Version disclosure in `README.txt`

### Mental Flow

```
1. Confirm Joomla
2. Identify version
3. Check /administrator/
4. Enumerate components
5. Search CVEs or try default creds
```

---

## Magento

### Indicators of Magento

```
/admin/ or /index.php/admin/
/app/etc/local.xml
/downloader/
Mage.Cookies (in JS)
```

### Enumeration Commands

```bash
# General detection
whatweb http://IP

# magescan
magescan scan:all http://IP

# Nuclei
nuclei -u http://IP -tags magento
```

### Key Targets

- `/downloader/` — Magento Connect Manager (common RCE vector)
- `app/etc/local.xml` — may contain DB credentials
- Admin panel brute force
- Outdated Magento version → known CVEs

### Mental Flow

```
1. Confirm Magento
2. Get version
3. Check /downloader/
4. Search CVEs
5. Try admin credentials
```

---

## Quick CMS Comparison

| CMS | Main Attack Vector | Key Tool |
|---|---|---|
| WordPress | Vulnerable plugins | wpscan |
| Drupal | Core RCE (Drupalgeddon) | droopescan, nuclei |
| Joomla | Vulnerable components | joomscan |
| Magento | Outdated core, /downloader/ | magescan |
