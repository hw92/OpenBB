# OpenBB Lab Environment

This directory contains experimental code and integrations for learning and testing purposes.

## Directory Structure

- `integrations/` - API and service integration experiments
- `data_sources/` - Custom data source implementations and tests
- `experiments/` - General experimentation and proof-of-concepts
- `notebooks/` - Jupyter notebooks for interactive testing

## Git Workflow

This is a safe lab environment on your fork of OpenBB. Here's how to work:

### Branch Strategy

```bash
# Main lab branch (you are here)
lab/data-integrations

# Create specific experiment branches
git checkout -b lab/test-polygon-api develop
git checkout -b lab/test-supabase develop
git checkout -b lab/custom-provider develop
```

### Safe Workflow

```bash
# 1. Make your changes in lab/* branches
# 2. Commit locally
git add .
git commit -m "Lab: Testing [your integration]"

# 3. Push to YOUR fork (safe!)
git push origin lab/test-your-feature

# 4. Switch back to develop when done
git checkout develop
```

### Stay Updated with Upstream

```bash
# Sync with official OpenBB repository
git fetch upstream
git checkout develop
git merge upstream/develop
git push origin develop
```

## Remotes

- `origin` = Your fork (hw92/OpenBB) - Safe to push
- `upstream` = Official OpenBB (OpenBB-finance/OpenBB) - Read only

## Quick Commands

```bash
# Check your current branch
git branch --show-current

# See all lab branches
git branch | grep lab/

# Create new experiment
git checkout -b lab/my-new-test develop

# Save work and switch context
git stash
git checkout other-branch
git stash pop
```

## Notes

- This directory (`lab/`) is for experiments only
- Never commit directly to `develop` branch
- Always work in `lab/*` branches
- Push experiments to your fork for backup
- Feel free to delete failed experiments
