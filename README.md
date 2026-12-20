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
git branch -M main
```

### First commit

If main branch is `main`:

```bash
git add .
git commit -m "{msg}"
git push -u origin main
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
