
## rewrite_on_each_generate

### Format
```yaml
rewrite_on_each_generate: <boolean>
```

### Purpose
Controls whether RewordApp produces **new randomized replacements** (for URL, MAC address, IPv6, numbers, and other rewriteable tokens) **every time output is generated**. When set to `true`, each run produces fresh, non‑repeating rewritten values; when `false`, the same detected values are rewritten consistently across runs.

---

## rewrite_url

### Format
```yaml
rewrite_url: <boolean>
```

### Purpose
Enables URL detection and rewriting. When set to `true`, RewordApp identifies URL‑like tokens in the input and replaces them according to the active rewrite rules.

---

### Supported Patterns
RewordApp currently detects URLs only when they appear in the following form:

```
<prefix><url><suffix>
```

Where:

- `<prefix>` and `<suffix>` are **punctuation only** (or empty)
- No letters or digits are attached directly to the URL

**Examples (supported):**

```
This website is "http://www.geekstrident.com"
This website is http://www.geekstrident.com.
```

These are detected because the surrounding characters are punctuation (`"`, `.`) or whitespace.

---

### Future‑Supported
RewordApp does **not** currently detect URLs when the prefix or suffix mixes punctuation with letters or numbers.

```
<prefix><url><suffix>
```

Where:

- `<prefix>` or `<suffix>` contains **letters**, **digits**, or **mixed characters**

**Examples (unsupported):**

```
[my website](http://www.geekstrident.com)
```

In this case, the URL is wrapped in Markdown syntax, so the prefix `(` and suffix `)` are fine, but the outer `[my website]` introduces letters adjacent to punctuation, which prevents detection.

---

## rewrite_mac

### Format
```yaml
rewrite_mac: <boolean>
```

### Purpose
Enables MAC‑address detection and rewriting. When set to `true`, RewordApp identifies MAC‑like tokens in the input and rewrites them according to the active rules.

---

### Supported Patterns
RewordApp detects MAC addresses only when they appear in the form:

```
<prefix><mac-address><suffix>
```

Where:

- `<prefix>` does **not** end with a hexadecimal character (`0–9`, `a–f`, `A–F`) or a MAC separator (`:`, `-`).
- `<suffix>` does **not** begin with a hexadecimal character or a MAC separator.

This ensures the MAC address is not “glued” to adjacent alphanumeric text.

**Examples (supported):**

```
11:22:33:aa:bb:cc
(11:22:33:aa:bb:cc, aa-bb-cc-11-22-33, 111.222.aaa.bbb)
11-22-33-aa-bb-cc
112233aabbcc
111.222.aaa.bbb
00-01-00-01-2B-9D-58-AC-C4-BD-E5-13-0C-B3
```

These formats are recognized because the surrounding characters do not interfere with MAC‑pattern detection.

---

### Rewrite Algorithm
RewordApp applies the following rules when rewriting MAC addresses:

- **Do not rewrite** the all‑zero (`00-00-00-00-00-00`) or all‑FF (`FF-FF-FF-FF-FF-FF`) addresses.
- **Do not rewrite** any octet with the value `00`.
- **Preserve the first six bytes** (the OUI).
- **Rewrite only the remaining bytes**, ensuring consistent formatting.

---

## rewrite_ipv4

### Format
```yaml
rewrite_ipv4: <boolean>
```

### Purpose
Enables IPv4‑address detection and rewriting. When set to `true`, RewordApp identifies IPv4‑like tokens in the input and rewrites them according to the active rules.

---

### Supported Patterns

RewordApp detects IPv4 addresses only when they appear in the form:

```
<prefix><ipv4-address>(/<subnet>)?<suffix>
```

Where:

- `<subnet>` is an integer from **1–32**.
- `<prefix>` does **not** end with a digit.
- `<suffix>` does **not** begin with a digit.

These constraints ensure the IPv4 address is not attached to surrounding numeric text.

**Examples (supported):**

```
192.168.1.10
192.168.1.10/30
(192.168.1.10, 172.100.1.50/30)
a1=192.168.1.10
```

**Examples (unsupported):**

```
a1192.168.1.10
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting IPv4 addresses:

- **Do not rewrite** the all‑zero address (`0.0.0.0`) or any IPv4 mask address.
- **Do not rewrite** any octet with the value `0`.
- **Do not rewrite** the subnet value.
- If **all octets** of the IPv4 address share the same value, generate a new address where **all octets** share a new (consistent) value.
- Otherwise, **preserve the first octet** and rewrite the remaining octets.


---

## rewrite_ipv6

### Format
```yaml
rewrite_ipv6: <boolean>
```

### Purpose
Enables IPv6‑address detection and rewriting. When set to `true`, RewordApp identifies IPv6‑like tokens in the input and rewrites them according to the active rules.

---

### Supported Patterns

RewordApp detects IPv6 addresses only when they appear in the form:

```
<prefix><ipv6-address>([/%]<subnet>)?<suffix>
```

Where:

- `<subnet>` is an integer from **1–128**.  
- `<prefix>` does **not** end with a hexadecimal character (`0–9`, `a–f`, `A–F`) or a colon (`:`).  
- `<suffix>` does **not** begin with a hexadecimal character or a colon.

These constraints ensure the IPv6 address is not attached to surrounding alphanumeric text.

**Examples (supported):**
```
::
::a
::a:b:c
a::
a::b
2701:946:200:8c1e::2dd0
fe80::4ec0:79ff:fedd:d656%5
fe80::4ec0:79ff:fedd:d656/30
2601:646:8200:8c1e:dd99:4c3f:4edc:ac40
(2701:946:200:8c1e::2dd0, fe80::4ec0:79ff:fedd:d656%5, ::, ::a, 2601:646:8200:8c1e:dd99:4c3f:4edc:ac40)
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting IPv6 addresses:

- **Do not rewrite** the all‑zero address (`::`) or the all‑FF address.  
- **Do not rewrite** any group with the value `0`.  
- **Do not rewrite** the subnet value.  
- If **all groups** of the IPv6 address share the same value, generate a new address where **all groups** share a new, consistent value.  
- If the address contains only **one non‑zero group**, rewrite that group while preserving structure.  
- Otherwise, **preserve the first non‑zero group** and rewrite the remaining groups.

---

## rewrite_number

### Format
```yaml
rewrite_number: <boolean>
```

### Purpose
Enables numeric detection and rewriting. When set to `true`, RewordApp identifies standalone number tokens in the input and rewrites them according to the active rules.

---

### Supported Patterns

RewordApp detects numbers only when they appear in the form:

```
<prefix><number><suffix>
```

Where:

- `<prefix>` is **not** an alphanumeric character.  
- `<suffix>` is **not** an alphanumeric character.

These constraints ensure the number is not attached to surrounding text (e.g., `abc123` is not treated as a number token).

**Examples (supported):**
```
56
12.99
.237
68.
(56, 12.99, 0.35, .237, 68., +24, -55.83)
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting numbers:

- Rewrite every **non‑zero digit**.  
- Preserve every **zero digit**.  

This ensures rewritten numbers maintain their original shape and zero structure while still producing obfuscated values.

---
## rewrite_file_permission

### Format
```yaml
rewrite_file_permission: <boolean>
```

### Purpose
Enables detection and rewriting of file‑permission tokens. When set to `true`, RewordApp identifies both Unix‑style and Windows‑style permission strings and rewrites them according to the active rules.

---

### Supported Patterns

RewordApp recognizes two major permission formats:

```
Nix‑like file permission
========================
<nix-file-type><owner><group><other><extended-attributes>

Windows file permission
=======================
<win-file-type><win-permission-5-characters>
```

Where:

- `<nix-file-type>` is one of: `d`, `l`, `c`, `b`, `p`, `s`, `w`, `-`.  
- `<owner>`, `<group>`, `<other>` are combinations of the standard permission triplets (`r`, `w`, `x`, `t`, `s`, `-`).  
- `<extended-attributes>` is one or two characters from: `+`, `@`, `.`, `-`.  
- `<win-file-type>` is either `d` or `-`.  
- `<win-permission-5-characters>` consists of any of: `r`, `h`, `s`, `a`, `i`, `l`, `-`.

**Examples (supported):**
```
drwxr-xr-x
-rw-r--r--

d-----
d-r---
dar--l
-a----
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting file‑permission strings:

- Preserve `<nix-file-type>`, `<win-file-type>`, and `<extended-attributes>`.  
- Rewrite `<owner>`, `<group>`, and `<other>` while preserving sticky bits (`t`, `T`) and special bits (`s`, `S`).  
- Rewrite characters in `<win-permission-5-characters>` only when the character is not `-`.

---

## rewrite_word

### Format
```yaml
rewrite_word: <boolean>
```

### Purpose
Enables detection and rewriting of word tokens. When set to `true`, RewordApp identifies standalone word segments and rewrites them according to the active rules.

---

### Supported Patterns

RewordApp treats a token as a word when it appears in the form:

```
<prefix><word><suffix>
```

Where:

- `<prefix>` consists only of punctuation characters.  
- `<suffix>` consists only of punctuation characters.  
- `<word>` is a sequence of characters containing **at least one alphanumeric character**.

This prevents accidental rewriting of punctuation-only segments or text fused with surrounding characters.

**Examples (supported):**
```
var1=2
-----a+++++
Geeks
Trident
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting a word:

- Preserve the letters **y** and **Y**.  
- Replace any of **i, o, u** with a randomly chosen value from `{i, o, u}`, without repetition; apply the same rule for uppercase.  
- Replace any of **a, e** with a randomly chosen value from `{a, e}`, without repetition; apply the same rule for uppercase.  
- Replace any of **b, c, d, f** with a randomly chosen value from that same set, without repetition; apply the same rule for uppercase.  
- Replace all remaining lowercase letters with a randomly chosen lowercase letter from the remaining pool, without repetition; apply the same rule for uppercase.  
- Replace **0 or 1** with a randomly chosen value from `{0, 1}`, without repetition.  
- Replace digits **2–9** with a randomly chosen value from `{2–9}`, without repetition.  
- If the word matches an **octal** pattern, generate a new valid octal value.  
- If the word matches a **binary** pattern, generate a new valid binary value.  
- If the word matches a **file path with a known extension**, preserve the extension and rewrite directory and base name.


