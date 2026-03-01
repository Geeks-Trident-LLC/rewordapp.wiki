### 🧩 What is RewordApp?
RewordApp is a text‑rewriting tool that transforms sensitive or internal information into **safe, obfuscated form**. It helps distributed teams share logs, configs, and technical details without exposing private data.

---

### 🛠️ How RewordApp decides what to rewrite?

RewordApp evaluates text using several categories of rewrite rules. Each category determines **what gets detected** and **how the rewrite is applied**.

**Rule types**

| Indicator | Rule-Type | Explanation |
|:---------:|:-----|:------------|
| 🔵 | Built‑in token rules | rewrite_on_each_generate, rewrite_url, rewrite_file_permission, rewrite_mac, rewrite_ipv4, rewrite_ipv6, rewrite_number, rewrite_word |
| 🔵 | Built‑in user‑editable token rules | rewrite_datetime (rewrite_date and rewrite_time coming soon) |
| 🔵 | Built‑in user‑editable line rules | unchanged_lines |
| 🟡 | User‑defined token rules | Users can define custom token rules with their own detection and rewrite logic |
| 🟡 | User‑defined overwrite rules | Users can override built‑in or user‑editable rules with their own algorithms |

RewordApp can operate entirely with built‑in rules, or you can extend and override behavior by defining your own rules in a rule file. This gives you full control over how text is detected, transformed, or preserved.

---

### 🖥️ Does RewordApp have a GUI?

Yes — you can launch the graphical interface with:

```bash
rewordapp --gui
```

or 

```bash
reword-app
```

---

### 💻 How do I use the CLI?

Run `rewordapp` with inline input text:

```bash
rewordapp --data "192.168.0.1"
```

Run `rewordapp` with an input file:

```bash
rewordapp --data-file dummy-data.txt
```

Run `rewordapp` with an input file and a rule file:

```bash
rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
```

---

### 🧪 Can I test rewrite rules before using them?

Yes. RewordApp never stores your raw input data in either CLI or GUI mode. You choose whether to save the generated obfuscated output or the generated rule file, so testing rewrite rules is safe and does not persist any data unless you explicitly save it.

➖➖➖➖➖➖

**CLI Mode**

RewordApp only writes data to disk when you explicitly use `--output-file` or `--save-rule-file`. When this happens, the CLI prints confirmation messages such as:

- `+++ Rewrite rule has been saved to '...'`
- `+++ Rewritten content has been saved to '...'`

**Example**

```powershell
(venv) PS C:\Users\tester\workspace\test_data> rewordapp --data "192.168.0.1" --output-file dummy-output.txt --save-rule-file dummy-rule.txt
+++ Rewrite rule has been saved to 'dummy-rule.txt'.
+++ Rewritten content has been saved to 'dummy-output.txt'.
(venv) PS C:\Users\tester\workspace\test_data>
```

If you saved these files accidentally, remove them manually:

```powershell
# PowerShell
del dummy-output.txt
del dummy-rule.txt

# Bash
rm dummy-output.txt
rm dummy-rule.txt
```

➖➖➖➖➖➖

**GUI Mode**

If you click the **Save** button, the GUI opens a *Save As* dialog that lets you store the generated obfuscated output. Once you confirm the save, the file is written to disk and must be removed manually if it wasn’t intended.

The GUI currently does not support loading a rule file directly. To use an existing rule file, copy its contents to the clipboard and paste them into the Rule Editor.

---

### 📄 What file types does RewordApp support?

**Plain‑text formats in pre‑beta**: These formats work well with the existing token‑based rewrite engine, which does not require awareness of nested structure or schema.

- ASCII text  
- Log files  
- Unstructured configuration files  

**Structured formats planned for late‑beta / RC**: Supporting these formats requires structural parsing so that rewrites preserve hierarchy, indentation, and key/value relationships.

- JSON  
- YAML  
- Structured configuration formats  

**Unsupported formats**: Unicode support may be added later as the pattern‑matching layer is optimized.

- Binary formats are not supported.  
- Unicode rewriting is not supported in the current version due to regex‑matching performance constraints. 

---

### 🔄 Are rewrites reversible?

| Indicator | Reversible? | Reason |
|:---------:|:------:|:--------|
| 🔴 | No | The rewrite process is one-way transformation. |

The rewrite process is intentionally one‑way: once a token is transformed, the original value cannot be reconstructed from the output. What *is* preserved is the **structural pattern** of the original token, which means someone could only “reverse” it by **guessing** based on that structure—not by decoding.

For example, the word **“running”** may be rewritten into any structurally similar output such as:

```
lozzuzx
sottutm
lixxoxh
...
```

The structural pattern of **“running”** is:

```
<consonant><vowel><consonant><repeat-consonant><vowel><repeat-consonant><consonant>
```

Every rewrite preserves this structure by generating a random sequence that follows the same pattern:

```
random of
<consonant><vowel><consonant><repeat-consonant><vowel><repeat-consonant><consonant>
```

Because only the **shape** is preserved—not the original characters—reversing a rewrite is only possible through **educated guessing**, not through deterministic recovery.

---

### 🧬 Does RewordApp modify meaning?
RewordApp preserves structure and intent. It only replaces sensitive values, not the surrounding context, so rewritten text remains readable and useful for debugging, AI prompts, and collaboration.

---

### 🌐 Can I use RewordApp with Gen‑AI tools?
Yes. RewordApp is designed to safely prepare text for AI systems by removing sensitive data while keeping context intact.

---

### 🐳 Can I run RewordApp in Docker?
| Indicator | Avail. Docs | Instructions|
|:---------:|:------:|:-------|
| 🟢 | Yes | [RewordApp Docker Setup Guide](https://github.com/Geeks-Trident-LLC/rewordapp/wiki/RewordApp-Docker-Setup-Guide) |

---

### 🧩 Can I embed RewordApp in my own application?
Yes. The `RewordBuilder` API lets you integrate rewriting logic directly into Python applications or automation workflows.

RewordBuilder accepts four parameters:

```
>>> from rewordapp import RewordBuilder
>>> 
>>> help(RewordBuilder)
Help on class RewordBuilder in module rewordapp.core:                                                                           

class RewordBuilder(builtins.object)
 |  RewordBuilder(
 |      text: str = '',
 |      data_file: str = '',
 |      rule_text: str = '',
 |      rule_file: str = ''
 |  ) -> None
...
```

**Example**
```
>>> from rewordapp import RewordBuilder
>>> builder = RewordBuilder(text="192.168.1.10")
>>> builder.rewritten
'192.119.9.89'
>>> 
```

---

### 🛡️ Does RewordApp store my data?

**Built-In Rules:**

| Indicator | Store Data | Reason |
|:---------:|:------:|:-------|
| 🟢 | No | When using only **BUILT‑IN** rules. |

**BUILT‑IN rules** include:

- Autogenerated token rules — `rewrite_on_each_generate`, `rewrite_file_permission`, `rewrite_url`, `rewrite_mac`, `rewrite_ipv4`, `rewrite_ipv6`, `rewrite_number`, `rewrite_word`
- User‑editable token rules — `rewrite_datetime` (and `rewrite_date` / `rewrite_time` in an upcoming release)
- User‑editable line rule — `unchanged_lines`

RewordApp does not upload, transmit, or store your content anywhere unless you explicitly save output files or rule files. Built‑in rules are fully self‑contained and never send data to external modules or services.

➖➖➖➖➖➖

**User-Defined Rules:**

| Indicator | Store Data | Reason |
|:---------:|:------:|:-------|
| 🟠 | Maybe | Potentially, when using **USER‑DEFINED** rules. |


**USER‑DEFINED rules** introduce uncertainty because they allow you to plug in your own modules:

```
<rule-name>:
  <type>: token | position
  <detect>: pattern | optional
  <priority>: k-th
  <perform>:
    <module>: module-name
    <function>: function-name
    <kwargs>:
      ...
```

or overwrite built‑in behavior:

```
overwrite:
  <builtin-rule>:
    <perform>:
      <module>: module-name
      <function>: function-name
      <kwargs>:
        ...
```

When these rules run, RewordApp passes data into the user‑provided function. These functions are **not created, owned, or controlled by RewordApp developers**, so their behavior—including whether they store, transmit, or log data—depends entirely on the module’s author. Users must review or contact those creators to understand how data is handled.

---

