# Quick Terminal Commands (Dump)

## Stash management

Reset current codebase to latest commit:

```bash
git reset --hard HEAD
```

Check stash list:

```bash
git stash list
```

Pop specific stash:

```bash
git stash pop stash@{1}
```

Drop specific stash:

```bash
git stash drop stash@{1}
```

## Repo Merging

Abort merge:

```bash
git merge --abort
```

## New empty repo

```bash
cd "C:\your\folder\path"
git init
git remote add origin {repo-name}
git remote -v
git branch -M main
```

### First commit

If main branch is `main`:

```bash
git add .
git status
git commit -m "{msg}"
git push -u origin main
git checkout -b develop # begin in new branch
git push origin develop
```

## Clone repo (and work on)

```bash
git clone {repo-name}
cd {repo-name}
code .
```

## Commit & push

```bash
git add .
git status
git commit -m "{msg}"
git push origin {branch}
```

## venv (and package installations)

### make and activate

```bash
python -m venv .venv
source venv\Scripts\activate
```

### install `requirements.txt` file

```bash
pip install -r requirements.txt
```

Manual package installations:
```bash
pip install package-name
pip freeze > requirements.txt # save to file
```

### deactivate

```bash
deactivate
```

## Dir and file management

Check current dir:
```bash
pwd
```

list file:

```bash
dir       # Windows CMD / PowerShell
ls        # Git Bash / Linux / macOS
ls -la    # Include hidden files
```

create dirs:

```bash
mkdir folder-name
mkdir folder1 folder2
```

create empty file:

```bash
type nul > filename.txt       # Windows CMD
New-Item filename.txt         # PowerShell
touch filename.txt            # Git Bash / Linux / macOS
```

del files & folders:

```bash
del filename.txt              # Windows CMD
rm filename.txt               # PowerShell / Git Bash / Linux
rmdir folder-name             # Empty directory
rmdir /s /q folder-name       # Windows CMD, recursive
rm -rf folder-name            # Git Bash / Linux / macOS
```

copy and move files (explanatory)

```bash
# Copy main.py into backup
cp main.py backup/

# Copy requirements.txt into docs
cp requirements.txt docs/

# Move config.py into src
mv config.py src/

# Rename main.py
mv main.py app.py

# Copy entire src folder
cp -r src backup/

# Move docs folder into backup
mv docs backup/
```

## check running processes

```bash
tasklist
```
