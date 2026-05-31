# XXE — XML External Entity Injection

Tags: `#xxe` `#web`

- **OWASP:** A05:2021 – Security Misconfiguration
- **CWE:** CWE-611

---

## What Is It?

A vulnerability where an application parses XML input and allows the definition of **external entities** inside `DOCTYPE`, without disabling external entity resolution.

An attacker can force the XML parser to read local files from the server.

---

## How It Works

### Vulnerable payload

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [
  <!ENTITY myFile SYSTEM "file:///etc/hosts">
]>
<root>
  <name>test</name>
  <email>&myFile;</email>
</root>
```

1. `<!ENTITY myFile SYSTEM "file:///etc/hosts">` instructs the parser to read `/etc/hosts`
2. `&myFile;` invokes the entity — the parser replaces it with the file contents
3. File contents appear in the response

---

## Why It Works

The XML parser has enabled:
- `DTD Processing`
- `External Entity Resolution`

Typical insecure default:

```java
// Feature NOT disabled → vulnerable
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", false);
```

---

## Impact

- Read sensitive local files
- Enumerate internal server configuration
- Obtain credentials or secrets
- Escalate to SSRF if remote URLs are allowed
- Chain to RCE in some environments

---

## Indicators During Pentest

- Application accepts XML as input
- Reflects entity content in the response
- XML parser errors visible
- `DOCTYPE` declarations not stripped
- `SYSTEM` entities resolved

---

## Exploitation Flow

```
1. Attacker sends malicious XML
2. Server parses XML
3. Parser processes DOCTYPE
4. Resolves external SYSTEM entity
5. Reads local file
6. Inserts content into processed XML
7. Application returns content in response
```

---

## Example Vulnerable Response

```xml
<email>127.0.0.1 localhost
::1       localhost</email>
```

The contents of `/etc/hosts` are reflected in the response.

---

## Mitigations

### Disable DTDs entirely (most secure)

```java
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
```

### Disable external entities only

```java
factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
```

### Use safer alternatives

- JSON instead of XML where possible
- Protocol Buffers
- Strict input validation and schema enforcement
