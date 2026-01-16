# GitHub Commits and Workflow #

## Workflow ##
The workflow for us will roughly be the same as [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow), this is slightly overkill for the size of our project, but primarily this will keep us from accidentally messing our codebase up.

## Commit Style ##
[@PkHutch](https://github.com/PkHutch) is a freak about Git, and [this](https://cbea.ms/git-commit/) is the best article that he has seen on how to write good commits, but for our project it isn't the end of the world if we're not sticking to a convention.

## Branch Names ##
Create branch names with issue-x when developing.

## Quick Reference ##

### Staging Files for Commit ###
```bash
# Stage a specific file
git add <filename>

# Stage all modified files, careful with this one, ideally check the files first
git status
git add .

# Discard changes to a file
git restore <filename>

# Remove changes from staging (but don't revert the changes)
git restore <filename> --staged
```

### Creating a Commit ###
```bash
# Open VI editor for commit message
git commit

# In VI editor:
# 1. Press 'i' to enter insert mode
# 2. Write your commit subject line (50 chars or less)
# 3. Press Enter twice to create a blank line
# 4. Write your detailed commit body (wrap at 72 chars)
# 5. Press Esc to exit insert mode
# 6. Type :wq and press Enter to save and quit
```

### Checking What's Staged ###
```bash
# High level differences
git status

# Low level differences
git diff

# Staged differences
git diff --staged
```

### Creating and Switching to a New Branch ###
```bash
# Ideally, switch to development first
git checkout development

# Pull down the remote changes from GitHub to make sure everything is up to date
git pull origin development

# Create branch from current location, clones your current local branch
git checkout -b issue-x
```

### Switch Between Branches ###
```bash
git checkout <branch-name>
# Or
git switch <branch-name>
```

### Update Your Local Branch With Latest Changes ###
```bash
# Make sure you're on the correct branch
git checkout development

# Pull latest changes
git pull origin development
```

### Push Your Changes to The Remote ###
```bash
git push origin <my-branch-name>
```

### Typical Workflow ### 
1. Assign yourself an issue or get an issue assigned to you
2. [Create a branch of the issue name](#creating-and-switching-to-a-new-branch)
3. [Make changes and stage them](#staging-files-for-commit)
4. [Add them as commits](#creating-a-commit)
5. [Push your branch up to the remote](#push-your-changes-to-the-remote)
6. Create a pull request