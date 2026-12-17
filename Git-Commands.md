# Essential Git Commands

This page documents the Git commands practised during the graduation internship.

## Configuration and Initialisation

| Command | Purpose |
| --- | --- |
| `git --version` | Check the installed Git version |
| `git config --list` | Display Git configuration |
| `git init` | Initialise a local repository |
| `git clone` | Copy a remote repository |

## File Tracking and Version Control

| Command | Purpose |
| --- | --- |
| `git status` | Check repository status |
| `git add .` | Stage modified and new files |
| `git commit -m "message"` | Record staged changes |
| `git log` | Display commit history |
| `git diff` | Compare unstaged changes |

## Branch Management

| Command | Purpose |
| --- | --- |
| `git branch` | Display local branches |
| `git checkout -b feature` | Create and switch to a new branch |
| `git checkout main` | Switch to the main branch |
| `git merge feature` | Merge a feature branch |

## Remote Repository Management

| Command | Purpose |
| --- | --- |
| `git remote -v` | Display remote repositories |
| `git push origin main` | Upload local commits |
| `git pull origin main` | Fetch and integrate remote changes |

## Basic Git Workflow

```bash
git status
git add .
git commit -m "Update project files"
git push origin main
```

[Return to Home](Home)