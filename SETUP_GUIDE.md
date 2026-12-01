# Learner Setup Guide — Windows & macOS

Please finish this setup **before the first session**. Budget about 1 hour, most of it waiting for downloads.

---

## 1. What you need at a glance

| # | Software | Needed for | Required? |
|---|----------|------------|-----------|
| 1 | **Python 3.14** (latest patch: **3.14.10**) | Everything | ✅ Required |
| 2 | **Git** | Cloning the course repo (on Windows, also gives you *Git Bash*) | ✅ Required |
| 3 | **VS Code** + *Python* & *Jupyter* extensions | Opening and running the notebooks | ✅ Required |
| 4 | **AWS CLI v2** | `RAG_AWS` and `multi-agent` projects | ✅ Required for AWS projects |
| 5 | **Docker Desktop** | `RAG_AWS` and `multi-agent` projects (local run and deploy to ECS) | ✅ Required for AWS projects |
| 6 | **WSL 2** (Windows only) | Needed by Docker Desktop on Windows | ✅ Windows only |

**Accounts and API keys** (you'll be told when each is needed):

| Key / Account | Used in |
|---------------|---------|
| **OpenAI API key** (paid, about $5 credit is enough) | Module 4 (product description writer), Module 5 (LangChain and chatbot notebooks) |
| **AWS account** with **Amazon Bedrock model access** enabled in `us-east-1` for *Titan Text Embeddings V2*, *Amazon Nova 2 Lite* and *Claude Sonnet* | `RAG_AWS`, `multi-agent` |
| **NewsAPI key** (free, from newsapi.org) | Module 1, `news_sentiment_dashboard.ipynb` |
| **Google API key + Custom Search Engine ID** (free tier) | `multi-agent` research agent |

> ⚠️ **Use Python 3.14 (3.14.10 as of Dec 2026), not 3.15.** Python 3.15 is the newest release, but TensorFlow (Module 3 ANN/RNN notebooks) has no build for 3.15 yet; TensorFlow 2.22 supports up to 3.14. If `winget`/`brew` gives you a newer 3.14.x patch, that is fine.

> 💾 **Disk space:** keep about **15 GB free**. TensorFlow, PyTorch and Docker images are large.

---

## 2. Windows 10 / 11 installation

Run these in **PowerShell**. Most installs use `winget`, which comes with Windows 10/11.

### Step 1 — Python 3.14 (3.14.10)
```powershell
winget install -e --id Python.Python.3.14
```
*Manual option:* download the **Windows installer (64-bit)** for 3.14.10 from https://www.python.org/downloads/release/python-31410/ and **tick "Add python.exe to PATH"** on the first screen.

Close PowerShell, open a new window, and check:
```powershell
python --version        # should print Python 3.14.x
```
> If `python` opens the Microsoft Store, turn off the alias: **Settings → Apps → Advanced app settings → App execution aliases** → switch off both *python.exe* and *python3.exe*.

#### 🔧 If `python` or `pip` is "not recognized": add Python to PATH using PowerShell

This happens when the installer didn't add Python to the **PATH** environment variable. Fix it yourself in a normal (non-admin) PowerShell window.

**1. Find where Python was installed.** The command prints the folder it finds:
```powershell
$py = @(
  "$env:LOCALAPPDATA\Programs\Python\Python314",   # "just for me" install (winget default)
  "C:\Program Files\Python314"                     # "all users" install
) | Where-Object { Test-Path "$_\python.exe" } | Select-Object -First 1
$py
```
If it prints nothing, Python isn't installed. Go back and redo Step 1.

**2. Add Python and its `Scripts` folder (where `pip` lives) to your user PATH permanently:**
```powershell
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$py*") {
  [Environment]::SetEnvironmentVariable("Path", "$py;$py\Scripts;$userPath", "User")
}
```

**3. Reload PATH in the current window**, or just close PowerShell and open a new one:
```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path","User") + ";" + [Environment]::GetEnvironmentVariable("Path","Machine")
```

**4. Check it worked:**
```powershell
python --version          # Python 3.14.x
pip --version             # pip ... (python 3.14)
(Get-Command python).Source   # should point to the Python314 folder, NOT ...\WindowsApps\python.exe
```

> **No-code alternative:** press **Win** and search *"Edit environment variables for your account"*. Select **Path** → **Edit** → **New**, then add both folders (for example `C:\Users\<you>\AppData\Local\Programs\Python\Python314` and `...\Python314\Scripts`). Use **Move Up** to put them at the top, click **OK**, and reopen PowerShell.

> **Last resort:** the Python launcher `py` usually works even when PATH is broken. Try `py -3.14 --version`, and `py -3.14 -m venv .venv` to create the venv.

### Step 2 — Git (includes Git Bash)
```powershell
winget install -e --id Git.Git
git --version
```

### Step 3 — VS Code
```powershell
winget install -e --id Microsoft.VisualStudioCode
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```

### Step 4 — AWS CLI v2
```powershell
winget install -e --id Amazon.AWSCLI
aws --version           # aws-cli/2.x
```
*Manual option:* https://awscli.amazonaws.com/AWSCLIV2.msi

### Step 5 — WSL 2 + Docker Desktop
Open PowerShell **as Administrator**:
```powershell
wsl --install
```
Restart your PC, then:
```powershell
winget install -e --id Docker.DockerDesktop
```
Start **Docker Desktop** from the Start menu, accept the terms, and wait until it says *Engine running*. Then check:
```powershell
docker --version
docker run hello-world
```
> Docker needs **virtualization** turned on in the BIOS. Most laptops have it on already. If Docker says it is off, check the BIOS or ask your IT team.

> On office laptops, `winget` or Docker may need **admin rights**. Ask IT in advance if you don't have them.

---

## 3. macOS installation (Intel & Apple Silicon M1/M2/M3/M4)

Run these in **Terminal**.

### Step 1 — Xcode Command Line Tools + Homebrew
```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
On **Apple Silicon**, run the two `echo`/`eval` lines that Homebrew prints at the end so `brew` gets added to your PATH. Then check:
```bash
brew --version
```

### Step 2 — Python 3.14 (3.14.10)
```bash
brew install python@3.14
python3.14 --version    # Python 3.14.x
```
> On a Mac, always type `python3.14` (or `python3` inside an activated venv). Don't use the system `python`.

#### 🔧 If `brew`, `python3.14` or `pip3` says "command not found": add them to PATH

macOS uses the **zsh** shell. Its PATH settings live in `~/.zprofile` and `~/.zshrc`. Run the fixes below in Terminal.

**1. Make sure Homebrew itself is on PATH.** This is the most common cause on Apple Silicon:
```bash
# Apple Silicon (M1/M2/M3/M4)
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
# Intel Mac: use this line instead
# echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile

source ~/.zprofile
brew --version
```
Not sure which Mac you have? Run `uname -m`. **arm64** means Apple Silicon and **x86_64** means Intel.

**2. Optional: make plain `python` and `pip` point to Python 3.14:**
```bash
echo 'export PATH="$(brew --prefix python@3.14)/libexec/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**3. Check it worked:**
```bash
which python3.14          # /opt/homebrew/bin/python3.14  (Intel: /usr/local/bin/python3.14)
python3.14 --version      # Python 3.14.x
python --version          # Python 3.14.x  (only if you did step 2)
```

> **Installed from python.org instead of Homebrew?** Open **Finder → Applications → Python 3.14** and double-click **"Update Shell Profile.command"**. Or add the path by hand:
> ```bash
> echo 'export PATH="/Library/Frameworks/Python.framework/Versions/3.14/bin:$PATH"' >> ~/.zprofile
> source ~/.zprofile
> ```

> **Still using the older bash shell?** Run `echo $SHELL` to check. If it prints `/bin/bash`, use `~/.bash_profile` instead of `~/.zprofile` / `~/.zshrc` in the commands above.

> After editing any profile file, **close and reopen Terminal and VS Code** so they pick up the new PATH.

### Step 3 — Git
```bash
brew install git
git --version
```

### Step 4 — VS Code
```bash
brew install --cask visual-studio-code
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```
> If `code` isn't found, open VS Code, press **Cmd+Shift+P**, and run *"Shell Command: Install 'code' command in PATH"*.

### Step 5 — AWS CLI v2
```bash
brew install awscli
aws --version
```

### Step 6 — Docker Desktop
```bash
brew install --cask docker
```
Open **Docker** from Applications, grant the permissions it asks for, and wait for *Engine running*. Then:
```bash
docker --version
docker run hello-world
```

---

## 4. Get the course code and create the notebook environment

The steps are the same on both platforms. Only the *activate* command is different.

```bash
git clone <REPO-URL-SHARED-BY-TRAINER>
cd gen-ai-repo-trainer
```

**Create a virtual environment for all the notebooks (modules 1–5):**

| Windows (PowerShell) | macOS (Terminal) |
|---|---|
| `python -m venv .venv` | `python3.14 -m venv .venv` |
| `.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |

> **Windows:** if activation fails with *"running scripts is disabled"*, run this once:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

Then install everything:
```bash
python -m pip install --upgrade pip
pip install -r requirements-notebooks.txt
```
This takes 10–20 minutes because TensorFlow and PyTorch are large.

**Download the NLTK data used by the NLP notebooks:**
```bash
python -c "import nltk; [nltk.download(p) for p in ['punkt','punkt_tab','stopwords','averaged_perceptron_tagger','averaged_perceptron_tagger_eng']]"
```

**Open the notebooks:** in VS Code, use *File → Open Folder* to open the repo, open any `.ipynb`, click **Select Kernel** (top right), and pick **`.venv`**.

---

## 5. Environments for the AWS projects

`RAG_AWS` and `multi-agent` **each need their own venv**. Their LangChain versions don't match the notebooks' versions.

**Windows**
```powershell
cd RAG_AWS
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
deactivate
cd ..\multi-agent
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS**
```bash
cd RAG_AWS && python3.14 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && deactivate
cd ../multi-agent && python3.14 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
```

**Connect the AWS CLI to your account** (the trainer will give you an access key, or you create one in IAM):
```bash
aws configure
#   AWS Access Key ID:     <your key>
#   AWS Secret Access Key: <your secret>
#   Default region name:   us-east-1
#   Default output format: json

aws sts get-caller-identity     # should print your account ID
```

> **Windows:** `RAG_AWS/ecs_deploy.sh` is a bash script. Run it from **Git Bash**, not PowerShell.
>
> **Apple Silicon Mac:** the project builds with `docker build --platform linux/amd64 ...` so the image runs on AWS Fargate. Keep that flag.

---

## 6. API keys — never hard-code them

Create a file named `.env` in the folder you're working in (`module-5/`, `multi-agent/`, and so on):
```
OPENAI_API_KEY=sk-...
```
For `multi-agent`, copy `.env.example` to `.env` and fill in the values. **Never commit a `.env` file to Git.**

---

## 7. Final checklist ✅

Run each command and confirm it prints a version:

```bash
python --version          # macOS: python3.14 --version  → 3.14.x
git --version
code --version
aws --version             # aws-cli/2.x
docker --version
docker run hello-world    # prints "Hello from Docker!"
```
Then, with the notebook venv active:
```bash
python -c "import numpy, pandas, sklearn, tensorflow, torch, transformers, langchain, openai, gradio; print('All good!')"
```

If any step fails, send the trainer a screenshot of the **full error message** and say which OS you're on (Windows or Mac, Intel or Apple Silicon).
