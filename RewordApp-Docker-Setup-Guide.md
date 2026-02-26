
## Project Structure

```
docker-rewordapp/
│
├── Dockerfile
├── requirements.txt
├── dummy-data.txt
└── dummy-rule.txt
```

> **Note:** If you don't already have a `dummy-rule.txt` file, you can generate one using the step1 and step2 in the **Run RewordApp** section.

---

### requirements.txt

```txt
pyyaml
genericlib
regexapp
rewordapp
```

---

### Dockerfile

```dockerfile
FROM python:3.12-slim

# Install system dependencies (if required)
RUN apt-get update && apt-get install -y --no-install-recommends \
    tk \
    && rm -rf /var/lib/apt/lists/*

# Set working directory
WORKDIR /app

# Copy dependency file
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application files
COPY . .

# Default command
CMD ["rewordapp", "--help"]
```

---

## Build the Docker Image

Run the following command in the project root directory:

```bash
docker build -t rewordapp-cli .
```

---

## Run RewordApp

### Step 1: Generate a Rule File (If It Does Not Exist)

RewordApp can auto‑generate an initial rewrite rule file based on the structure and patterns found in your data:

```bash
docker run --rm \
  -v "$PWD:/app" \
  rewordapp-cli \
  rewordapp --data-file dummy-data.txt --save-rule-file dummy-rule.txt
```

**PowerShell equivalent:**

```powershell
docker run --rm `
  -v "$($PWD.Path):/app" `
  rewordapp-cli `
  rewordapp --data-file dummy-data.txt --save-rule-file dummy-rule.txt
```

This command:

- Reads `dummy-data.txt`
- Infers rewrite rules from the data
- Saves them to `dummy-rule.txt`

---

### Step 2: Review & Modify the Rule File (Optional)

Open `dummy-rule.txt` in your preferred editor and adjust the rewrite rules until the obfuscation output matches your needs.

---

### Step 3: Run RewordApp with Your Custom Rule File

After finalizing the rule file, run:

```bash
docker run --rm \
  -v "$PWD:/app" \
  rewordapp-cli \
  rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
```

**PowerShell equivalent:**

```powershell
docker run --rm `
  -v "$($PWD.Path):/app" `
  rewordapp-cli `
  rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
```

This command:

- Reads `dummy-data.txt`
- Loads rewrite rules from `dummy-rule.txt`
- Outputs the rewritten (obfuscated) content to standard output

---

## Demo 1

### Use `dummy-data.txt`

Below is a sample snippet from a Linux command:

> `ls -la | head -5`

```text
total 188
drwxr-x--- 18 vboxuser vboxuser  4096 Feb 25 20:04 .
drwxr-xr-x  4 root     root      4096 Feb  3 03:21 ..
-rw-------  1 vboxuser vboxuser  5011 Feb 21 01:38 .bash_history
-rw-r--r--  1 vboxuser vboxuser   220 Mar 31  2024 .bash_logout
```

---

### Create `dummy-rule.txt`

Generate an initial rewrite rule file based on the structure of the data:

```powershell
# powershell command
docker run --rm `
  -v "$($PWD.Path):/app" `
  rewordapp-cli `
  rewordapp --data-file dummy-data.txt --save-rule-file dummy-rule.txt
```

The generated `dummy-rule.txt` will look similar to:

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

---

### Modify `dummy-rule.txt`

You can now extend or adjust the rules. For example, enabling datetime rewriting:

```yaml
#########################################################################
# See the full list of rewrite rules in the wiki:
# https://github.com/Geeks-Trident-LLC/rewordapp/wiki/Rewrite-Rule-Editor
#########################################################################
rewrite_on_each_generate: true
rewrite_word: true
rewrite_number: true
rewrite_file_permission: true
rewrite_datetime: yes, 6, 3
```

---

### Rewrite Using the Updated Rule File

Run RewordApp again with your modified rule file:

```powershell
PS C:\Users\tester\workspace\docker> docker run --rm `
  -v "$($PWD.Path):/app" `
  rewordapp-cli `
  rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
2026-02-26 00:09:43.203439 - /root/.regexapp/user_references.yaml file is created.
jijet 477
d--xrw-r-x 47 qcikogaw qcikogaw  3069 Jan 31 16:03 .
d--xrw-rw-  3 wiij     wiij      3069 Jan  9 05:18 ..
----r-xr-x  4 qcikogaw qcikogaw  8044 Jan 31 08:30 .cegn_nugjiwy
----rwxrwx  4 qcikogaw qcikogaw   110 Kew 24  1013 .cegn_tilioj
PS C:\Users\tester\workspace\docker>
```

---

## Demo 2

### Use `dummy-data.txt`

Below is a sample snippet captured from a Windows PowerShell command:

> `(dir | Out-String).Trim() | Out-File -FilePath dummy-data.txt -Encoding ascii`

```text
Directory: C:\Users\tester\workspace\docker


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
-a----         2/25/2026   2:15 PM            447 Dockerfile                                                           
-a----         2/25/2026  12:06 PM            249 dummy-data.txt                                                       
-a----         2/25/2026   2:17 PM             39 requirements.txt

```

---

### Create `dummy-rule.txt`

Generate an initial rewrite rule file based on the structure of the data:

```powershell
# powershell command
docker run --rm `
  -v "$($PWD.Path):/app" `
  rewordapp-cli `
  rewordapp --data-file dummy-data.txt --save-rule-file dummy-rule.txt
```

The generated `dummy-rule.txt` will look similar to:

```yaml
#########################################################################
# See the full list of rewrite rules in the wiki:
# https://github.com/Geeks-Trident-LLC/rewordapp/wiki/Rewrite-Rule-Editor
#########################################################################
rewrite_on_each_generate: true
rewrite_word: true
rewrite_file_permission: true
rewrite_number: true
```

---

### Modify `dummy-rule.txt`

You can now extend or adjust the rules. For example, enabling datetime rewriting:

```yaml
#########################################################################
# See the full list of rewrite rules in the wiki:
# https://github.com/Geeks-Trident-LLC/rewordapp/wiki/Rewrite-Rule-Editor
#########################################################################
rewrite_on_each_generate: true
rewrite_word: true
rewrite_number: true
rewrite_file_permission: true
rewrite_datetime: yes, 2, 3
unchanged_lines: 4
```

---

### Rewrite Using the Updated Rule File

Run RewordApp again with your modified rule file:

```powershell
PS C:\Users\tester\workspace\docker> docker run --rm `
>>   -v "$($PWD.Path):/app" `
>>   rewordapp-cli `
>>   rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
2026-02-26 00:23:20.668270 - /root/.regexapp/user_references.yaml file is created.
Cozabwuzy: D:\Ilazl\wkciu\huzglneba\cubgaz


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-h----         2/19/2026   3:09 PM            663 Cubgazdoxa
-h----         1/11/2026  12:09 PM            764 cikky-cewe.txt
-h----         2/23/2026   1:36 PM             24 zapiozakarwl.txt

PS C:\Users\tester\workspace\docker>
```

---

## Cleanup (Optional)


**Cleaning Up Images**
If you want to remove the image you built or pulled:

```powershell
docker rmi rewordapp-cli
```

Or remove all unused images:

```powershell
docker image prune -f
```

---

**Full Cleanup (Containers + Images + Cache)**
If you want a full reset after experimenting:

```powershell
docker system prune -a -f
```

This removes:

- Stopped containers  
- Unused images  
- Unused networks  
- Build cache  

