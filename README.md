# GitHub for AI Beginners: Save, Undo & Sync Any Project

Free companion starter kit for **`@LearnAIwithHappy`** video:
> **"GitHub for AI Beginners: Save, Undo & Sync Any Project"**

Give your AI coding agent an instant 3-second undo button, a branch sandbox for risky edits, a `.gitignore` safety shield against leaked secrets, and clean Windows ↔ Mac sync.

---

## Step 1: Install Git & the GitHub CLI (`gh`)

Everything is 100% free. First sign up at [github.com](https://github.com) if you don't have an account yet.

### Windows (PowerShell)
```powershell
winget install Git.Git
winget install GitHub.cli
```
> **Windows Gotcha:** Close and **reopen** your terminal window after installing so Windows picks up the new tools, then verify:
```powershell
git --version
gh --version
```

### macOS (Terminal + Homebrew)
Need Homebrew first? Install it at [brew.sh](https://brew.sh), then run:
```bash
brew install git gh
git --version
gh --version
```

---

## Step 2: Create Your First Empty Private Repo

1. Click the green **`New`** button in GitHub.
2. Name it something clean like `my-okf-project`.
3. Select **Private** (always start personal AI workspaces as Private).
4. **Leave all 3 unchecked:** `Add a README`, `.gitignore`, and `license` — starting empty avoids a common first-push error.
5. Click **Create repository**.

---

## Step 3: Create a Fine-Grained Personal Access Token (PAT)

Never hand an AI agent your GitHub password. A **Fine-Grained PAT** works like a single-room hotel keycard that expires automatically:

1. Profile picture (top right) → **Settings** → scroll to bottom of left sidebar → **Developer settings**
2. **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
3. Name it `agy-okf-starter`, pick a **90-day** expiration
4. **Repository access:** choose **Only select repositories** → pick `my-okf-project`
5. **Repository permissions:** set **Contents** = `Read and write` and **Pull requests** = `Read and write`
6. Click **Generate token** and copy it right away (GitHub only shows it once; never paste tokens into code files or commit them).

---

## Step 4: Connect `GH_TOKEN` Outside Your Project Folder

Store the token as a user environment variable (`GH_TOKEN`) completely outside your project folder, then wire Git with `gh auth setup-git`:

### Windows (PowerShell)
```powershell
[Environment]::SetEnvironmentVariable("GH_TOKEN", "PASTE_YOUR_TOKEN_HERE", "User")
```
Close and reopen PowerShell, then run:
```powershell
gh auth setup-git
gh auth status
```

### macOS (`zsh` Terminal)
```bash
echo 'export GH_TOKEN="PASTE_YOUR_TOKEN_HERE"' >> ~/.zshrc
source ~/.zshrc
gh auth setup-git
gh auth status
```

When `gh auth status` prints a green checkmark, your terminal and AI agent can push cleanly.

---

## Plain-English Prompts for Antigravity / AI Coding Agents

Once `gh` is connected, drive Git in plain English:

* **First push of your OKF folder:**
  > *"Verify my GitHub connection, set my Git name and email if this is my first time, make sure `.gitignore` blocks secret files, and push this folder to my new private repo."*
* **Safe branch sandbox before a big change:**
  > *"Start a new branch for this feature so `main` stays untouched."*
* **Review what the AI changed:**
  > *"Show me the diff of what changed before we commit."*
* **Wrap up & sync across machines:**
  > *"Wrap up, update `docs/log.md` with a Next Step, write a clear multi-line commit message, and push to GitHub."*

---

## Top 5 GitHub Habits for AI Builders

1. **Commit before big AI prompts** — always save before a boss fight so you have a 3-second undo point.
2. **Branch for risky ideas** — keep `main` working while your AI experiments on a side track.
3. **Never commit `.env`, API keys, or tokens** — an unencrypted secret in a public repo isn't a secret; it's a surprise cloud invoice. Let [`.gitignore`](./.gitignore) and Fine-Grained PATs protect you.
4. **Write real commit messages explaining *why*** — `"fixed stuff"` at 11 PM tells Future You nothing on Tuesday morning.
5. **Push whenever you `wrap up`** — keep your code and your OKF memory ([`AGENTS.md`](./AGENTS.md), [`docs/index.md`](./docs/index.md), [`docs/log.md`](./docs/log.md)) locked together in the cloud.

---

## Your 5-Minute Undo Challenge

Try this right after pushing your OKF folder:
1. Ask Antigravity to intentionally scramble a harmless test file (`test_notes.txt`).
2. Inspect the damage (`git diff`), then tell Antigravity: *"Rewind `test_notes.txt` back to my last clean commit."*
3. Watch your mistake vanish in 3 seconds — once you feel that safety net work once, you will never worry about breaking code with AI again.
