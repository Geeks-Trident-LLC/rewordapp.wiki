All rewrite rules **must be defined in dictionary‑style YAML format**.

---

## 1. Token Rewrite Rules

### Autogenerate Token Rules

These rules automatically detect and rewrite specific token types.

**Supported keys:**

- `rewrite_on_each_generate`  
- `rewrite_url`  
- `rewrite_mac`  
- `rewrite_ipv4`  
- `rewrite_ipv6`  
- `rewrite_number`  
- `rewrite_file_permission`  
- `rewrite_word`

**Value:**  
- Boolean (`true` / `false`)

**Examples:**

- `rewrite_ipv4: true`  
  → Scans the entire text and rewrites all IPv4 addresses.

- `rewrite_ipv6: false`  
  → Scans the entire text but preserves IPv6 addresses.

- `rewrite_on_each_generate: true`  
  → Forces regeneration of rewritten content every time output is produced.

---

### User‑Defined Token Editing Rules

These rules allow precise control over *where* and *how* a token is rewritten.

Each rule uses the format:

```
rule_name: flag, index, width
```

Where:

- **flag** — `True | False | Yes | No`  
- **index** — integer token position in the line  
  - Positive or negative  
  - Counting starts at **1** or **–1**, not 0  
- **width** — whole number or `null | none | eol`

---

#### rewrite_datetime

**Example 1**

- Line:  
  `drwxr-xr-x 1 user1 197609 0 Dec 3 15:49 ./`
- Datetime spans **index 6 → 9**
- Rule:  
  `rewrite_datetime: yes, 6, 3`
- Output example:  
  `drwxr-xr-x 1 user1 197609 0 Nov 7 17:32 ./`

**Example 2**

- Line:  
  `Lease Expires . . . : Saturday, February 4, 2026 12:57:36 PM`
- Datetime starts at **index –6** and continues to end of line
- Rule:  
  `rewrite_datetime: yes, -6, null`
- Output example:  
  `Lease Expires . . . : Friday, January 9, 2026 11:08:20 AM`

---

#### rewrite_date

Same structure as `rewrite_datetime`:

- `flag` — `True|False|Yes|No`  
- `index` — positive or negative integer  
- `width` — whole number or `null|none|eol`

---

#### rewrite_time

Same structure as above:

- `flag` — `True|False|Yes|No`  
- `index` — positive or negative integer  
- `width` — whole number or `null|none|eol`

---

## 2. Unchanged Line Rules

> **Note:** Unchanged rules apply only to **line ranges**, not individual tokens.

### unchanged_lines

You may specify unchanged lines using **string format** or **list format**.

---

#### String Format

Supports:

- Individual indices:  
  `idx-k, idx-j, ..., idx-n`
- Mixed sequences and ranges:  
  `idx-k, ..., idx-j:idx-m, idx-n, ...`

Where:

- **idx** — integer line number (positive or negative)  
- Counting starts at **1** or **–1**, not 0

**Examples:**

- `"unchanged_lines: -4, -2"`  
  → Keeps lines at indices –4 and –2.

- `"unchanged_lines: 1, -4:0"`  
  → Keeps the first line and the last four lines.

---

#### List (Pair) Format

Supports:

- Index pairs:  
  `[idx-k, idx-n]`  
  `[idx-k, null]`  
  `[idx-k, eof]`
- Condition pairs:  
  `[start, stop]`
- Mixed formats:  
  `[start, idx-n]`, `[start, eof]`, `[idx-k, stop]`

Where:

- **idx** — integer line index (positive or negative)  
- **start/stop** — partial or full line‑content match

**Examples:**

- `unchanged_lines: [-4, eof]`  
  → Keeps the last four lines.

- `unchanged_lines: [1, 5]`  
  → Keeps the first four lines.

- `unchanged_lines: ['Packets: Sent = 4', 'Minimum = 12ms']`  
  → Keeps all lines from the one matching `"Packets: Sent = 4"`  
    through the one matching `"Minimum = 12ms"`.

---

## Demo

Rewrite rules are defined in **dictionary‑style YAML** and control how RewordApp transforms text.

One example: rewriting the output of a Linux `ping -c4 www.xyz.com` command and auto‑generating rewrite rules:

```yaml
#########################################################################
# See the full list of rewrite rules in the wiki:
# https://github.com/Geeks-Trident-LLC/rewordapp/wiki/Rewrite-Rule-Editor
#########################################################################
rewrite_on_each_generate: true
rewrite_word: true
rewrite_url: true
rewrite_ipv4: true
rewrite_number: true
```

Another example: rewriting the output of `ls -la` and auto‑generating rules:

```yaml
#########################################################################
# See the full list of rewrite rules in the wiki:
# https://github.com/Geeks-Trident-LLC/rewordapp/wiki/Rewrite-Rule-Editor
#########################################################################
rewrite_on_each_generate: true
rewrite_word: true
rewrite_number: true
rewrite_file_permission: true
```

To make rewritten `ls -la` output more readable by transforming the datetime fields, simply add a `rewrite_datetime` rule:

```yaml
...
rewrite_number: true
rewrite_datetime: yes, 6, 3
```

---


## Sample Rules

```yaml
rewrite_on_each_generate: true
rewrite_word: false
rewrite_url: false
rewrite_ipv6: false
rewrite_ipv4: false
rewrite_number: false
rewrite_datetime: yes, -6, none
```

```yaml
rewrite_on_each_generate: true
rewrite_word: false
rewrite_url: true
rewrite_ipv4: true
rewrite_number: false
unchanged_lines: -3, -1
```

```yaml
rewrite_on_each_generate: true
rewrite_word: true
rewrite_url: true
rewrite_ipv4: true
rewrite_number: true
unchanged_lines:
- 'Packets: Sent = 4'
- Minimum = 12ms
```

---
