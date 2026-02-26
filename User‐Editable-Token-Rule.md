## rewrite_datetime

### Format
```yaml
rewrite_datetime: <boolean>, <start_index>, <width>
```

Where:

- **`<boolean>`** may be `yes`, `no`, `true`, or `false`.  
- **`<start_index>`** is the position of the non‑space token to begin rewriting.  
  - Counting starts at **1** from the left.  
  - Counting starts at **–1** from the right.  
- **`<width>`** is the number of consecutive non‑space tokens to include.  
  - Accepts a natural number or one of: `eol`, `none`, `null`.  
  - `eol`, `none`, and `null` all mean “rewrite until the last token”.

---

### Purpose

Enables detection and rewriting of date and time tokens. When set to `true` or `yes`, RewordApp identifies datetime segments and rewrites them according to the active rules while preserving the original formatting structure.

---

### Supported Patterns

RewordApp treats a token as a datetime when it appears in the form:

```
<prefix><datetime><suffix>
```

Where:

- `<prefix>` consists only of zero or punctuation characters.  
- `<suffix>` consists only of zero or punctuation characters.  
- `<datetime>` matches a wide range of standard and common formats, including:
  - RFC822, RFC850, RFC1036, RFC1123, RFC2822, RFC3339, RFC7231, RFC5322  
  - ISO8601  
  - Common user date/time formats  
  - Common user date‑only formats  

This prevents accidental rewriting of punctuation‑only segments or text fused with surrounding characters.

**Examples (supported):**

```
ISO8601
=======
2026-02-14T12:57:36.123+05:30
2026-045T12:57:36Z
2026-045T12:57:36.123Z
2026-W06-6T12:57:36

RFC5322
=======
Sat, 07 Feb 2026 12:57:36 -0800
...

Custom user formats
===================
02-15-2026 08:30:40.123 PM +02:30
February 15, 2026 8PM
Feb 15, 2026 08:30
20260215 08:30:40
20260215083040.123+02:30
02-15-2026 08:30 +02:30
02-15-2026 08:30:40.123 UTC
15-02-2026 08:30:40 +02:30
15/02/2026 08:30
15.02.2026 08:30:40
```

---

### Rewrite Algorithm

RewordApp applies the following rules when rewriting a datetime:

1. **Parse the raw datetime** into a Python `datetime` object (the *original datetime*).  
2. **Generate a randomized datetime** with constraints:
   - Same year as the original.  
   - Month randomly chosen from `1–9` or `10–12`.  
   - Day randomly chosen from `1–9` or `10–28`.  
   - Hour randomly chosen from `0–9`, `10–12`, or `13–23`.  
   - Minute randomly chosen from `0–9` or `10–59`.  
   - Second randomly chosen from `0–9` or `10–59`.  
3. **Ensure the generated datetime is earlier** than the original datetime.  If original value is `Jan 1, 2026 00:00:00`, the generated datetime must fall in the previous year (2025).
4. **Reconstruct the rewritten datetime** so that its textual structure matches the original format.  
   - Example:  
     - Original: `"Feb  3 03:21"`  
     - Generated: `"May 09 09:48"`  
     - Corrected output: `"May  9 09:48"` (preserving spacing and token widths)

---



