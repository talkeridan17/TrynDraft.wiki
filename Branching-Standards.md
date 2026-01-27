# Branching Standards

## Overview

Use a simple, flexible branching strategy that works for both code and documentation.

## Branch Types

### Main Branches
- `main` - Stable, production-ready code
- `dev` - Development branch (default for most work)

### Feature Branches

For new features and major changes:

feature/[initials]/[short-description]

**Examples:**

- `feature/it/auth-system`
- `feature/it/synergy-calculator`

### Documentation Branches  

For documentation and planning updates:

docs/[initials]/[short-description]

**Examples:**

- `docs/it/update-readme`
- `docs/it/add-user-stories`

## Simple Workflow

### For Code Features:

1. Branch from `dev`: `git checkout -b feature/it/your-feature`
2. Make your changes
3. Test and commit
4. Create PR to `dev`
5. Assign reviewers

### For Documentation:
1. Branch from `dev`: `git checkout -b docs/it/update-planning`
2. Update documentation
3. Create PR to `dev`
4. Assign reviewers

## Best Practices

- Keep branches focused and short-lived
- Delete merged branches
- Use descriptive names
- Test code before PRs

## Need Help?

Open an issue if you're unsure which branch to use for your changes.



