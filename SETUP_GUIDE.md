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
| **GitHub account** (free, see Section 4) | Cloning repos, pushing your own work |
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

## 4. GitHub account, Git identity and your first repository

Do this section **after Git and VS Code are installed** (Section 2 or 3). You will:
1. create a GitHub account,
2. tell Git your name and email (otherwise your first commit fails),
3. sign in to GitHub from VS Code,
4. create a repository on github.com and clone it from the VS Code terminal,
5. practise the everyday Git commands.

### 4.1 Create a GitHub account (browser — same on Windows and macOS)

1. Go to **https://github.com/signup**.
2. Enter your **email address**, a **password** (at least 15 characters, or 8+ with a number and a lowercase letter) and a **username**.
   > Pick a professional username (for example `firstname-lastname`). It appears in all your repository URLs: `https://github.com/<username>/<repo>`.
3. Solve the verification puzzle and click **Create account**.
4. GitHub emails you a **launch code**. Enter it on the page to verify your email.
5. Choose the **Free** plan when asked. Skip the personalisation questions if you like.
6. **Turn on two-factor authentication (2FA):** click your profile picture (top right) → **Settings** → **Password and authentication** → **Enable two-factor authentication**. Use an authenticator app on your phone (Microsoft Authenticator, Google Authenticator, etc.) and **save the recovery codes** somewhere safe.
7. *(Recommended)* Hide your personal email from commits: **Settings → Emails** → tick **Keep my email addresses private**. GitHub shows you a private address like `12345678+username@users.noreply.github.com`. You can use it in Step 4.2.

### 4.2 Set your Git username and email (one-time, required before your first commit)

If you skip this, your first `git commit` fails with:
```
Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

fatal: unable to auto-detect email address (got 'user@LAPTOP-XXXX.(none)')
```

Git stamps every commit with a name and an email. Set them once, globally, for your user account. **Use the same email as your GitHub account** (or the `noreply` address from 4.1 step 7) so GitHub links the commits to your profile.

**Windows** — open **PowerShell** (or the VS Code terminal):
```powershell
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
```

**macOS** — open **Terminal** (or the VS Code terminal):
```bash
git config --global user.name "Your Full Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

> `init.defaultBranch main` makes new local repos use `main`, the same as GitHub.
> `core.autocrlf` stops Windows and Mac line endings from showing every line as "changed" when learners on both systems share a repo.

**Check the settings** (both OS):
```bash
git config --global --list
# user.name=Your Full Name
# user.email=you@example.com
# init.defaultbranch=main
# core.autocrlf=...
```
Made a typo? Run the same `git config --global ...` command again with the correct value; it overwrites the old one.

> The values are saved in a file in your home folder: `C:\Users\<you>\.gitconfig` on Windows, `~/.gitconfig` on macOS.

### 4.3 Link your GitHub account with VS Code

**Step 1 — Sign in to GitHub inside VS Code (both OS)**
1. Install the GitHub extension (from PowerShell on Windows or Terminal on macOS):
   ```bash
   code --install-extension GitHub.vscode-pull-request-github
   ```
2. In VS Code, click the **Accounts** icon (the person icon at the bottom of the left sidebar) → **Sign in with GitHub to use GitHub Pull Requests**.
3. Your browser opens. Sign in to GitHub and click **Authorize Visual Studio Code**. If the browser asks to open VS Code, allow it.
4. Back in VS Code, the Accounts icon now shows your GitHub username.

**Step 2 — Let Git (in the terminal) use the same login**

GitHub **does not accept your account password** in the terminal. Sign in through the browser instead:

| Windows | macOS |
|---|---|
| Git for Windows includes **Git Credential Manager**. The first time you `git push` (or clone a private repo), a **"Connect to GitHub"** window opens → click **Sign in with your browser** → **Authorize**. Windows remembers the login in *Credential Manager*. | Inside the **VS Code terminal**, VS Code handles the login for you: on the first `git push`, click **Allow** when VS Code says *"The extension 'GitHub' wants to sign in using GitHub"*. To use Git from the normal **Terminal** app too, install Git Credential Manager once: `brew install --cask git-credential-manager`. macOS saves the login in *Keychain*. |

### 4.4 Create a new repository on github.com (browser)

1. Sign in at **https://github.com**.
2. Click the **+** icon (top right) → **New repository**.
3. Fill in the form:
   - **Repository name:** for example `genai-practice` (no spaces; use `-`).
   - **Description:** optional.
   - **Public** or **Private:** either is fine for practice.
   - Tick **Add a README file** (this makes the repo non-empty, so cloning is easier).
   - **Add .gitignore:** choose the **Python** template (keeps `.venv`, `__pycache__` etc. out of Git).
4. Click **Create repository**.
5. On the repository page, click the green **<> Code** button → **HTTPS** tab → click the **copy** icon. The URL looks like:
   ```
   https://github.com/<username>/genai-practice.git
   ```

### 4.5 Clone the repository from the VS Code terminal

1. Open VS Code and open a terminal: **Terminal → New Terminal** (shortcut ``Ctrl+` `` on both Windows and macOS).
   - Windows: the terminal is **PowerShell** by default.
   - macOS: the terminal is **zsh** by default.
2. Go to the folder where you keep your projects and clone the repo.

**Windows (PowerShell)**
```powershell
mkdir $HOME\Projects -Force
cd $HOME\Projects
git clone https://github.com/<username>/genai-practice.git
cd genai-practice
code -r .
```

**macOS (Terminal / zsh)**
```bash
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/<username>/genai-practice.git
cd genai-practice
code -r .
```

`code -r .` reopens the VS Code window on the cloned folder. You should see `README.md` and `.gitignore` in the Explorer.

> **GUI alternative:** in VS Code press **Ctrl+Shift+P** (Windows) / **Cmd+Shift+P** (macOS) → **Git: Clone** → **Clone from GitHub** → pick your repository → choose a folder → **Open**.

### 4.6 Basic Git operations (add → commit → push → pull)

Run these inside the cloned folder in the VS Code terminal. The Git commands are **identical on Windows and macOS**; only the file-creation command differs.

**1. Create a file** (or just create it in VS Code with *File → New File*):

| Windows (PowerShell) | macOS (Terminal) |
|---|---|
| `Set-Content hello.py 'print("Hello, GitHub!")'` | `echo 'print("Hello, GitHub!")' > hello.py` |

**2. Check, stage, commit, push:**
```bash
git status                         # hello.py is listed as "Untracked"
git add hello.py                   # stage one file   (git add .  stages everything)
git commit -m "Add hello.py"       # save a snapshot locally
git push                           # upload to GitHub (first push asks you to sign in, see 4.3)
```
Refresh the repository page on github.com; `hello.py` is now there.

**3. Other everyday commands:**
```bash
git pull                           # download changes made on GitHub or by others
git log --oneline                  # list commits, newest first
git diff                           # show unstaged changes
git restore <file>                 # throw away unstaged changes to a file
git branch                         # list branches (* marks the current one)
git switch -c feature-x            # create and switch to a new branch
git push -u origin feature-x       # push the new branch to GitHub the first time
git remote -v                      # show which GitHub URL this folder is linked to
```

> **GUI alternative:** the **Source Control** icon in the VS Code sidebar (**Ctrl+Shift+G** / **Cmd+Shift+G**) does the same thing: **+** to stage, type a message, **Commit**, then **Sync Changes** to push and pull.

### 4.7 Common Git errors and fixes

| Error message | Cause | Fix |
|---|---|---|
| `Author identity unknown ... Please tell me who you are` | Name and email not set | Do **4.2**, then run `git commit` again |
| `Support for password authentication was removed` | You typed your GitHub password in the terminal | Use the browser sign-in from **4.3**, not your password |
| `Permission denied` / `403` when pushing | Git saved a login for a different GitHub account | **Windows:** Start → *Credential Manager* → **Windows Credentials** → remove `git:https://github.com`. **macOS:** open *Keychain Access* → search `github.com` → delete the entry. Then `git push` again and sign in with the right account |
| `Repository not found` | Wrong URL, or private repo and you're not signed in | Check the URL with `git remote -v`; sign in as in **4.3** |
| `rejected ... (fetch first)` | GitHub has commits you don't have locally | `git pull`, then `git push` |
| `src refspec main does not match any` | Nothing has been committed yet | `git add .` and `git commit -m "first commit"`, then push |
| `'git' is not recognized` (Windows) / `command not found: git` (macOS) | Git not installed or terminal opened before install | Redo Git install (Section 2 Step 2 / Section 3 Step 3) and open a **new** terminal |

---

## 5. Get the course code and create the notebook environment

The steps are the same on both platforms. Only the *activate* command is different. Make sure you finished **Section 4.2** (Git name and email) first.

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

## 6. Environments for the AWS projects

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

## 7. API keys — never hard-code them

Create a file named `.env` in the folder you're working in (`module-5/`, `multi-agent/`, and so on):
```
OPENAI_API_KEY=sk-...
```
For `multi-agent`, copy `.env.example` to `.env` and fill in the values. **Never commit a `.env` file to Git.**

---

## 8. Final checklist ✅

Run each command and confirm it prints a version:

```bash
python --version          # macOS: python3.14 --version  → 3.14.x
git --version
git config --global user.name    # prints your name (Section 4.2)
git config --global user.email   # prints your email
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
