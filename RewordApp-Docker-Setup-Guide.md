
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

## requirements.txt

```txt
yaml
genericlib
regexapp
rewordapp
```

---

## Dockerfile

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

### Step 1: Generate Rule File (If It Does Not Exist)

RewordApp can infer a starting rule file based on the structure of your data:

```bash
docker run --rm \
  -v "$PWD:/app" \
  rewordapp-cli \
  rewordapp --data-file dummy-data.txt --save-rule-file dummy-rule.txt
```

This command:

* Reads `dummy-data.txt`
* Generates rule definitions
* Saves them to `dummy-rule.txt`

---

### Step 2: Modify the Rule File (Optional)

Manually edit `dummy-rule.txt` until you are satisfied with the obfuscation rules.

---

### Step 3: Run with Custom Rule File

Once the rule file is finalized, run:

```bash
docker run --rm \
  -v "$PWD:/app" \
  rewordapp-cli \
  rewordapp --data-file dummy-data.txt --rule-file dummy-rule.txt
```

This command:

* Reads `dummy-data.txt`
* Loads rewrite rule from `dummy-rule.txt`
* Outputs the rewritten content to the console (standard output)

---

## Demo 1

*Add your demonstration example here.*

---

## Demo 2

*Add your second demonstration example here.*
