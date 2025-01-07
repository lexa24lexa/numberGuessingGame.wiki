![git_workflow_diagram_v2](https://github.com/user-attachments/assets/8da3e205-0235-4cc4-9209-95dc28ab5db7)

## Main Branch: `main`

### Purpose:
- The primary branch containing the stable production-ready code.

### Usage:
- All releases are merged into `main`.
- **No direct commits are allowed**; changes should come from the `testing/`, `doc/` or `hotfix/` branches.
- Requires approval from at least **1 member** before merging into.

---

## Development Branch: `development`

### Purpose:
- Serves as the base branch for active development.

### Usage:
- Developers branch off from `development` to work on features or fixes.
- Merges from `feature/` branch are integrated here.
- Requires approval from at least **1 member** before merging into.

---

## Feature Branches: `feature/<name>`

### Purpose:
- Used for developing new features or implementing specific tasks.

### Naming Convention:
- Replace `<name>` with a short, descriptive feature identifier (e.g., `feature/login` or `feature/dashboard`).

### Usage:
- Branch from `development`.
- Merge back into `development` when complete and reviewed.

---

## Test Branch: `test`

### Purpose:
- Serves as the staging area for testing changes before release.
- Testing implementation should be implemented in this branch, if needed.

### Usage:
- Integrates completed features from `development` for testing.
- Merge into `main/` based on testing results.

---

## Hotfix Branch: `hotfix/<name>`

### Purpose:
- For urgent fixes to production code.

### Naming Convention:
- Replace `<name>` with a short, descriptive identifier for the fix (e.g., `hotfix/critical-bug` or `hotfix/security-patch`).

### Usage:
- Branch from `main` for immediate fixes to production issues.
- After resolving the issue:
  - Merge into `main` to apply the fix to production.
  - Merge into `development` to ensure the fix is reflected in ongoing development.

---

## Documentation Branch: `doc/<name>`

### Purpose:
- For updates in the README.md.

### Naming Convention:
- Replace `<name>` with a short, descriptive identifier for the documentation (e.g., `doc/updateSingleton`).

### Usage:
- Branch from `main` or from your working branch for immediate update.
- Branch back into `main` to apply the updates.

---

## Workflow Summary

1. **Feature Development:**
   - Create a `feature/` branch from `development` for new tasks.
   - Merge back into `development` upon completion and review.

2. **Testing:**
   - Use the `test/` branch to stage and validate changes.
   - Merge into `main`.

3. **Hotfixes:**
   - Create a `hotfix/` branch from `main` for critical production issues.
   - Merge back into both `main` and `development`.

4. **Documentation:**
   - Create a `doc/` branch from `main` for documentation update.
   - Merge back into `main`.
---

This layout ensures a clear path for code changes from development to production while allowing for rapid resolution of urgent issues.