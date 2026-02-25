## Setup Python Virtual Environment

### Create Virtual Environment

This demonstration uses **PowerShell on Windows 11** with an existing Python installation.

```powershell
PS C:\Users\user1> python --version
Python 3.14.3

# If workspace does not exist, create one
PS C:\Users\user1> mkdir workspace
PS C:\Users\user1> cd workspace

# Create virtual environment
PS C:\Users\user1\workspace> python -m venv test_venv
```

---

### If Activation Fails

If activation fails with an **Execution Policy** error such as:

> “… running scripts is disabled on this system …”

You can allow script execution **for your user only** by running:

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Then activate the virtual environment again:

```powershell
PS C:\Users\user1\workspace> .\test_venv\Scripts\Activate.ps1
(test_venv) PS C:\Users\user1\workspace>
```

---

### Install RewordApp

```powershell
(test_venv) PS C:\Users\user1\workspace> pip install rewordapp
Collecting rewordapp
  Using cached rewordapp-0.3.2-py3-none-any.whl.metadata (8.5 kB)
...
[notice] A new release of pip is available: 25.3 -> 26.0.1
[notice] To update, run: python.exe -m pip install --upgrade pip
(test_venv) PS C:\Users\user1\workspace>
```

---

### Quick Test

Before launching the GUI, verify that the **tkinter** module is available in your Windows Python installation.  
Running the command below should open a small window with a **Quit** button.  
Close the test window by clicking **Quit**.

```powershell
(test_venv) PS C:\Users\tester\workspace> python -m tkinter
```

---

**Launch the Reword Application (GUI)**: Run either command to start the RewordApp GUI

```powershell
(test_venv) PS C:\Users\tester\workspace> rewordapp --gui
```

or

```powershell
(test_venv) PS C:\Users\tester\workspace> reword-app
```

---

## Explore GUI Interface

<img width="1201" height="772" alt="rewordapp-gui-interfaces1" src="https://github.com/user-attachments/assets/e8753e6b-9220-461d-9d43-0e7dfb71b7f7" />

---

## Rewrite Workflow

1. **Load Text**  
   Load content either from a file or directly from the clipboard.

2. **Generate Rewritten Content**  
   Click **Reword** to produce new obfuscated output.

3. **Inspect the Obfuscated Result**  
   Choose the viewing mode that best fits your review style:
   - **Simple View** — preview directly in the output window  
   - **Interleave View (line‑by‑line)** — click **Weave**  
   - **Top‑Down View** — click **Stack**  
   - **Side‑by‑Side View** — click **Pair**

4. **Edit Rewrite Rules**  
   Click **Rule** to open the Rule Editor.  
   Adjust rules as needed, then click **OK** to apply changes.

5. **Iterate Until Satisfied**  
   Repeat rewriting and rule adjustments until the obfuscation meets your clarity and privacy requirements.

6. **Export the Result**  
   Save the rewritten output to a file or copy it to the clipboard.

---

## Cleanup

Remove Python Virtual Environment

```powershell
(test_venv) PS C:\Users\tester\workspace> deactivate
PS C:\Users\tester\workspace> cd $home
PS C:\Users\tester> Remove-Item -Path $home\workspace\test_venv -Recurse -Force
PS C:\Users\tester>
```

---

(Optional) Delete the Entire Workspace Directory

If you want to remove the whole workspace:

```powershell
PS C:\Users\tester> Remove-Item -Path $home\workspace -Recurse -Force
```
