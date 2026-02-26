## unchanged_lines

### Format

#### String-Value Formats
```yaml
unchanged_lines: <idx-i>, <idx-j>, ..., <idx-n>
unchanged_lines: <idx-i>, <matching-text-i>, ..., <matching-text-k>, <idx-n>
unchanged_lines: <idx-i>, <idx-j>:<idx-k>, ..., <idx-n>
unchanged_lines: <idx-i>, <idx-j>:<width>, ..., <idx-n>
```

**Index and Range Rules**

- **`<idx-i>`, `<idx-j>`, `<idx-k>`, `<idx-n>`** represent line positions.
  - Counting starts at **1** from the top (downward).
  - Counting starts at **–1** from the bottom (upward).
  - `"null"` or `"none"` is treated as the **first line**.
  - `"eof"` is treated as the **last line**.

- **`<idx-j>:<idx-k>`** defines a line range from *j* to *k*.
  - Both indices may be positive or negative.
  - `<idx-j>` must be **less than** `<idx-k>`.
  - `"null"` or `"none"` for `<idx-j>` means the first line.
  - `"null"`, `"none"`, or `"eof"` for `<idx-k>` means the last line.

- **`<idx-j>:<width>`** defines a starting index and a number of lines to include.
  - `"null"` or `"none"` for `<idx-j>` is interpreted as the first line.
  - **`<width>`** specifies a starting index and a number of consecutive lines to include.  
    - Must begin with the prefix **`w`** (e.g., `w3`, `w10`).  
    - The numeric portion must be an integer **greater than zero**.
    - This prefix requirement ensures width‑based ranges cannot be mistaken for numeric indices.

**Matching‑Text Rules**

- **`<matching-text-i>`** or **`<matching-text-k>`** must contain **at least one non‑digit character**.
- If the matching text contains a comma, it must be escaped using the placeholder "\_\_comma\_\_".
- Matching‑text values **must not** be `"null"`, `"none"`, or `"eof"` because these conflict with index semantics.  
- Matching‑text pairs allow selecting lines based on content rather than numeric position.

---

#### Pair Formats

```yaml
unchanged_lines: [<idx-i>, <idx-k>]
unchanged_lines: [<idx-i>, <width>]
unchanged_lines: [<start>, <stop>]
unchanged_lines: [<start>, <idx-k>]
unchanged_lines: [<start>, <width>]
unchanged_lines: [<idx-i>, <stop>]
```

Multiple pairs may be combined:

```yaml
unchanged_lines: [
  [<idx-i>, <idx-k>],
  [<idx-i>, <width>],
  ...,
  [<start>, <stop>]
]
```

---

**Index and Range Rules**

- **`<idx-i>` and `<idx-k>`** represent explicit line positions.  
  - Counting starts at **1** from the top (downward).  
  - Counting starts at **–1** from the bottom (upward).  
  - `"null"` or `"none"` is interpreted as the **first line**.  
  - `"eof"` is interpreted as the **last line**.

- **`<width>`** specifies a starting index and a number of consecutive lines to include.  
  - Must begin with the prefix **`w`** (e.g., `w3`, `w10`).  
  - The numeric portion must be an integer **greater than zero**.
  - This prefix requirement ensures width‑based ranges cannot be mistaken for numeric indices.

---

**Matching‑Text Rules**

- **`<start>`** or **`<stop>`** must contain **at least one non‑digit character**.  
- Matching‑text values **must not** be `"null"`, `"none"`, or `"eof"` because these conflict with index semantics.  
- Matching‑text pairs allow selecting lines based on content rather than numeric position.


---

### Purpose

Identifies line‑preservation criteria and ensures those lines remain unchanged during rewriting. This is useful for headers, footers, metadata blocks, or any region that must remain intact.

---

### Rewrite Algorithm

1. Convert all criteria (indices, ranges, widths, and matching‑text rules) into a resolved list of line indices.  
2. Exclude those lines from rewriting so they remain unchanged in the final output.
