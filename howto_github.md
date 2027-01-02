## 1. How to create a new repo
You can create a GitHub repository in the browser in under a minute, or from your terminal using the GitHub CLI.

### Option 1: On GitHub.com (Fastest)

1. **Open the creation form:**
Sign in to GitHub, click **+** in the upper-right corner, and choose **New repository**.

2. **Name and describe it:**
Choose the **Owner** (personal account or organization), enter a short **Repository name**, and optionally add a description.


3. **Set visibility and starter files:**
Select **Public** or **Private**. Toggle **Add README** on if you want an immediate starting branch; optionally add a `.gitignore` or license.


4. **Create and clone:**
Click **Create repository**, then clone the HTTPS or SSH URL locally (`git clone <url>`) so you can edit and push commits.


### Option 2: GitHub CLI (`gh`)

Make sure [GitHub CLI](https://cli.github.com/) is installed and authenticated with `gh auth login`:

* **New repo + local clone:** `gh repo create my-project --public --clone`
* **Push an existing local folder:** `gh repo create my-project --private --source=. --push`
* **Organization repo:** prefix the name with `org-name/repo-name`

### Option 3: Local Git + Empty Remote

If you created an empty repository on GitHub (no README) and already have code locally:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main

```
## 2. How to upload existing local repo

### Option 3: Local Git + Empty Remote

If you created an empty repository on GitHub (no README) and already have code locally:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main

```

## 3. How to setup local git for github
To connect local Git to GitHub, install Git, set your commit identity, choose SSH or HTTPS authentication, and verify access to GitHub.

### 1. Install Git

* **macOS:** Run `git --version`. If prompted, install Xcode Command Line Tools, or install via Homebrew (`brew install git`).
* **Windows:** Install [Git for Windows](https://git-scm.com/downloads/win) and keep the default `PATH` options.
* **Linux (Debian/Ubuntu):** Run `sudo apt update && sudo apt install git`.

Verify with:

```bash
git --version

```

### 2. Configure Identity and Default Branch

Set the name and email Git attaches to commits (use your GitHub noreply address if you keep your email private):

```bash
git config --global user.name "Your Name"
# use github no reply email
# <ID>+<username>@users.noreply.github.com
# e.g., 12345678+octocat@users.noreply.github.com 
git config --global user.email "you@example.com"
git config --global init.defaultBranch main

```

Verify with `git config --list --show-origin`.

### 3. Authenticate with GitHub

Pick one transport method; SSH avoids repeated prompts without managing tokens manually.

#### Option A: SSH (Recommended)

1. Generate a key:
```bash
ssh-keygen -t ed25519 -C "you@example.com"

```


2. Start `ssh-agent` and load the key:
```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

```


3. Copy `~/.ssh/id_ed25519.pub` and add it under **GitHub -> Settings -> SSH and GPG keys -> New SSH key**.
4. Test the connection:
```bash
ssh -T git@github.com

```


Expected result: a message greeting your GitHub username.

#### Option B: HTTPS + GitHub CLI

1. Install [GitHub CLI](https://cli.github.com/).
2. Sign in and configure Git credentials:
```bash
gh auth login

```


3. Verify with `gh auth status`.

### 4. Test Push/Pull on Your Repo

Clone using the URL matching your auth choice (`git@github.com:<owner>/<repo>.git` for SSH or `[https://github.com/](https://github.com/)<owner>/<repo>.git` for HTTPS), make a commit, and run `git push`.
